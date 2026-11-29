---
title: "The Semantic Layer That Wasn't: A Tiered Intent Classifier, ONNX, and Knowing Your Fallbacks / 伪装成语义层的词法兜底：分层意图分类器、ONNX 与认清你的 fallback"
date: 2026-11-28
categories: [engineering, llm, ai-infra]
tags: [intent-classification, embeddings, onnx, bm25, tf-idf, code-review]
---

> 黄金，不会埋在人人路过的地方。
> *Gold is never buried where everyone walks past.*

The best fix I made this week added zero dependencies and deleted more code than it wrote. It wasn't a clever optimization — it was realizing the right tool had been sitting in the repo the whole time, and the new code had walked right past it to grab the dumbest option on the shelf.

本周我做的最好的一个修复，没有引入任何依赖，删掉的代码还比新增的多。它算不上什么聪明的优化——只是意识到：正确的工具一直就躺在仓库里，而新写的代码从它旁边走过，顺手抄起了货架上最笨的那个。

This is a walkthrough of the whole thing: the review, the "wait, that's a bug" moment, a deep dive into three ways to build a sub-LLM classification tier, the trade-off, and the fix.

下面是完整的复盘：code review、"等等，这是个 bug"的瞬间、对"如何构建一个不走 LLM 的分类层"的三种方案的深入剖析、取舍，以及最终的修复。

## Part 1 · The setup: a defense-in-depth classifier / 背景：一个纵深防御的分类器

The code under review was a `/crew` task router that decides whether a developer's natural-language request is a **direct action** (close a PR, re-run CI — an atomic operation) or an **agent loop** (bump a version, refactor a module — a code-synthesis sprint). It used a textbook three-tier cascade:

被 review 的代码是一个 `/crew` 任务路由器，判断开发者的自然语言请求属于 **direct action**（关 PR、重跑 CI——原子操作）还是 **agent loop**（升版本、重构模块——写代码的冲刺）。它用了一个教科书式的三层级联：

| Tier | Method / 方法 | Latency / 延迟 | Token cost / token 成本 |
|------|------|------|------|
| 1 | Deterministic regex / 确定性正则 | ~0ms | 0 |
| 2 | Few-shot semantic similarity / few-shot 语义相似度 | <10ms | 0 |
| 3 | Structured SLM/LLM JSON output / 结构化 SLM/LLM | ~200-800ms | 有 |

This is a good pattern. Google Dialogflow, Rasa, and Amazon Lex all layer "rule → ML → LLM" so that 90%+ of traffic is resolved for free, and only the genuinely ambiguous edge cases pay for a model call. The architecture was right. The *implementation of Tier 2* was where the gold was buried.

这个模式本身是好的。Google Dialogflow、Rasa、Amazon Lex 都用"规则 → ML → LLM"的分层，让 90%+ 的流量零成本解决，只有真正模糊的边缘 case 才去花一次模型调用的钱。架构是对的——金子埋在 **Tier 2 的实现**里。

## Part 2 · The "wait, that's a bug" moment / "等等，这是个 bug"的瞬间

Tier 2 is supposed to be the *semantic* layer. Here's what it actually did:

Tier 2 本该是**语义**层。它实际上是这么写的：

```python
from portal_api.small_models import HashingEmbedder
embedder = HashingEmbedder()          # hand-picked the fallback

def _cos(v1, v2): ...                  # hand-rolled cosine
sim_direct = max(_cos(q, embedder.embed(ex)) for ex in DIRECT_EXEMPLARS)
```

Three things jumped out. It *directly instantiated* `HashingEmbedder` — a char-n-gram feature-hashing embedder whose own class flag says `semantic = False`. It re-implemented cosine similarity that already existed as `small_models.cosine`. And it re-implemented a nearest-example loop that already existed as `small_models.FewShotClassifier`.

有三点一眼就刺眼。它**直接 new 了** `HashingEmbedder`——一个字符 n-gram 特征哈希 embedder，这个类自己的标志位就写着 `semantic = False`。它重新实现了一遍 cosine，而 `small_models.cosine` 早就存在。它又重新实现了一遍最近邻循环，而 `small_models.FewShotClassifier` 早就存在。

But the real problem was the first one. The repo's `small_models.py` has a clean slot architecture:

但真正的问题是第一点。仓库的 `small_models.py` 有一套干净的 slot 架构：

```
slot        semantic backend (when available)        offline fallback
embedder    bge-small via fastembed (ONNX, CPU)      char-n-gram hashing
```

`get_embedder()` returns the **real ONNX `BAAI/bge-small-en-v1.5`** model whenever small models are enabled, and only falls back to `HashingEmbedder` when fastembed isn't installed or the machine is offline. By hardcoding `HashingEmbedder()`, the new code **permanently used the lexical fallback — even in production where the ONNX model was right there, loaded and ready.** The semantic tier was never actually semantic.

`get_embedder()` 在小模型开启时会返回**真正的 ONNX `BAAI/bge-small-en-v1.5`**，只有在 fastembed 没装或离线时才回退到 `HashingEmbedder`。而硬编码 `HashingEmbedder()` 意味着新代码**永远只用词法兜底——哪怕在生产环境里 ONNX 模型就在那儿、已加载、随时可用。**那个"语义层"从来就不语义。

> 改变温度很难，但是改变温度计就容易多了。
> *Changing the temperature is hard; changing the thermometer is easy.*

The irony: the author reached for the thermometer (a new semantic layer) but swapped in a broken one. The temperature — a real embedder — was already available for free.

讽刺的是：作者去够那支温度计（一个新的语义层），却换上了一支坏的。而真正的温度——一个真正的 embedder——本来就免费可用。

## Part 3 · Deep dive: three ways to build Tier 2 / 深入：Tier 2 的三种构建方式

Once you accept that Tier 2 should do *semantic* matching cheaply, the question becomes: with what? Here are the three realistic options, judged against this exact use case — short PR/CI commands, few classes, few-shot exemplars.

一旦你接受 Tier 2 应该**廉价地做语义匹配**，问题就变成：用什么做？下面是三个现实的选项，针对的正是这个具体场景——短 PR/CI 指令、类别少、few-shot 样本。

### 1. ONNX quantized sentence-transformer (bge-small via fastembed) — what the repo already uses / repo 实际在用的

`fastembed` compiles `BAAI/bge-small-en-v1.5` (33M params, 384 dims) into an **ONNX graph** and runs INT8 quantized inference on CPU via `onnxruntime` — ~3-8ms per sentence, ~90MB model. It produces **dense semantic vectors**: the cosine of "terminate the PR" and "close the pull request" is high *even with no shared words*. That's exactly the capability Tier 2 needs — handle the phrasings and synonyms that Tier 1's regex can't catch, without spending an LLM's tokens. And this use case fits it perfectly: short sentences, few classes, few-shot is enough.

`fastembed` 把 `BAAI/bge-small-en-v1.5`（33M 参数、384 维）编译成 **ONNX 图**，用 `onnxruntime` 在 CPU 上做 INT8 量化推理——单条 ~3-8ms，模型 ~90MB。它产出**稠密语义向量**："terminate the PR" 和 "close the pull request" 的 cosine 很高，**即使没有共同词**。这正是 Tier 2 该有的能力——接住 Tier 1 正则抓不到的句式和同义改写，还不用花 LLM 的 token。而本场景非常适合它：句子短、类别少、few-shot 就够。

### 2. TF-IDF vectorizer — lexical, but smarter than HashingEmbedder / 词法，但比 HashingEmbedder 聪明

TF-IDF weights each word by its **inverse document frequency** across the few-shot corpus: words like "pr" and "the" that appear in every example get down-weighted, while signal words like "abandon" and "rerun" get boosted. The current `HashingEmbedder`, by contrast, is **unweighted char-n-gram hashing** — every 2/3-gram counts equally, so high-frequency noise tokens weigh as much as signal tokens. That's precisely why it's weak even *as a lexical scheme*. Conclusion: if you must stay purely lexical (e.g. you refuse to download any model), TF-IDF beats the existing HashingEmbedder — but it still can't catch synonym rewrites.

TF-IDF 用**逆文档频率**给每个词加权："pr"、"the" 这种每条都出现的词被压低权重，"abandon"、"rerun" 这种信号词被拉高。而现在的 `HashingEmbedder` 是**无权重的 char n-gram 哈希**——每个 2/3-gram 等权，高频噪声词和信号词一样重。这正是它**即便作为词法方案也偏弱**的原因。结论：如果你必须留在纯词法（比如坚决不下载任何模型），TF-IDF 比现有的 HashingEmbedder 好——但它仍然抓不到同义改写。

### 3. BM25 — the king of lexical retrieval, but not the tool here / 检索排序界的王者，但不是这里的工具

BM25 adds, on top of TF-IDF, **term-frequency saturation** (a word appearing 10 times isn't 10× as important) and **document-length normalization**. It's designed for "long query × long document" retrieval ranking, and its score isn't a symmetric vector cosine. This use case is **short-sentence-vs-short-sentence symmetric similarity plus classification** — BM25's length normalization barely applies, and forcing it in feels wrong. Conclusion: BM25 belongs in your RAG retrieval layer (`rag.py`), not in this dispatch classifier.

BM25 在 TF-IDF 基础上加了**词频饱和**（一个词出现 10 次不等于 10 倍重要）和**文档长度归一化**。它是为"长查询 × 长文档"的检索排序设计的，打分不是对称的向量 cosine。本场景是**短句对短句的对称相似度 + 分类**——BM25 的长度归一化基本用不上，硬套反而别扭。结论：BM25 适合你的 RAG 检索层（`rag.py`），不适合这个 dispatch 分类器。

### The one-line trade-off / 一句话取舍

**A semantic tier should use a semantic backend (ONNX bge-small, already in the repo) → the correct fix is to route through `get_embedder()`, not to add a new dependency. TF-IDF/BM25 are candidates for the lexical fallback, and BM25 stays in RAG.**

**语义层就该用语义 backend（ONNX bge-small，repo 已有）→ 正确修法是路由过 `get_embedder()`，而不是引入新依赖。TF-IDF/BM25 是词法 fallback 的备选，BM25 留给 RAG。**

## Part 4 · The fix / 修复

The fix routes Tier 2 through the shared embedder slot, exactly like the repo's other call sites (`work_repo.py`) already do. The hand-rolled cosine and nearest-example loop are deleted — `FewShotClassifier` does both.

修复让 Tier 2 走共享的 embedder slot，和仓库里其他调用点（`work_repo.py`）已有的写法完全一致。手搓的 cosine 和最近邻循环都删掉了——`FewShotClassifier` 两件事都干了。

```python
@lru_cache(maxsize=1)
def _dispatch_classifier():
    from portal_api import small_models
    # get_embedder() -> ONNX bge-small when enabled, lexical fallback otherwise
    return small_models.FewShotClassifier(small_models.get_embedder(), _load_exemplars())

def _dispatch_mode_semantic(text):
    clf = _dispatch_classifier()
    scores = clf.scores(text)
    floor = _T2_FLOOR[clf.embedder.semantic]   # 0.62 semantic, 0.55 lexical
    ...
```

Two subtleties worth encoding while I was there:

顺手还固化了两个值得记下来的细节：

- **Thresholds differ by backend family.** A dense semantic model has a higher *baseline* cosine between unrelated sentences than a sparse lexical one, so the same `0.55` floor that's fine for hashing produces false positives on bge-small. The fix keys the floor on `embedder.semantic` (0.62 vs 0.55) instead of hardcoding one magic number for both regimes.
- **阈值按 backend 分档。** 稠密语义模型在无关句子之间的*基线* cosine 比稀疏词法模型更高，所以对哈希够用的 `0.55` floor 用在 bge-small 上会产生误报。修复让 floor 以 `embedder.semantic` 为键（0.62 vs 0.55），而不是用一个魔数套两种 backend。

- **The `action` fallback was semantically muddy.** When the semantic tier couldn't pin the exact sub-action, the old code returned the string `"direct_action"` — which collided with the name of the `mode` field. Now it returns `None` and lets the downstream do a second pass. Don't invent a confident-looking answer you don't have.
- **`action` 的兜底值语义含糊。** 语义层定不了具体 sub-action 时，旧代码返回字符串 `"direct_action"`——和 `mode` 字段重名了。现在返回 `None`，交给下游做二次判断。别编一个你其实没有的、看起来很笃定的答案。

The proof it mattered: a live run on the ONNX backend classified `"shut this pull request down"` — a word-order variant that Tier 1's regex misses *and* that isn't a verbatim exemplar — correctly as `direct_action` at confidence 0.84, logged as `tier=semantic latency_ms=3.1`. The old HashingEmbedder would have fumbled that reordering.

它确实有用的证据：在 ONNX backend 上跑 `"shut this pull request down"`——一个 Tier 1 正则抓不到、**也不是** exemplar 原文的语序变体——被正确判为 `direct_action`，置信度 0.84，日志记作 `tier=semantic latency_ms=3.1`。旧的 HashingEmbedder 会被这个语序打乱搞砸。

## Part 5 · The lessons / 教训

**Read the fallback's class flag before you trust it.** `semantic = False` was right there on `HashingEmbedder`. The whole bug is the distance between "it has an `.embed()` method" and "it produces semantic vectors."

**在你信任一个 fallback 之前，先读它类上的标志位。** `semantic = False` 就明明白白写在 `HashingEmbedder` 上。整个 bug 就是"它有个 `.embed()` 方法"和"它产出语义向量"之间的那段距离。

**The best fix is often subtraction.** Adding a dependency is the instinct when you want a capability. But here the capability existed behind a factory function; the fix was to *stop bypassing it* and delete the duplicate code. Less surface, more correct.

**最好的修复往往是做减法。** 想要一种能力时，加依赖是本能。但这里能力就藏在一个工厂函数背后；修复是**别再绕过它**，然后删掉重复代码。更少的面、更对的行为。

**Make your tiers attributable.** The single highest-leverage thing you can add to a cascade classifier is a structured log line recording *which tier decided, the verdict, the confidence, and the latency.* When a router misroutes, that one line is the difference between a five-minute fix and an afternoon of guessing.

**让你的每一层可归因。** 给一个级联分类器能加的最高杠杆的东西，就是一行结构化日志，记录**哪层做的决策、判了什么、置信度多少、花了多久。**当路由器路由错了，这一行就是"五分钟修好"和"猜一下午"之间的差别。

> 当一项技术先进到超出普通人的理解范围时，它看起来就和魔法没有区别。
> *Any sufficiently advanced technology is indistinguishable from magic.* — Arthur C. Clarke

A 90MB ONNX model turning two differently-worded sentences into near-identical vectors still feels like magic. The engineering discipline is making sure the magic is actually plugged in — and not quietly shorted out by a one-line import of the fallback.

一个 90MB 的 ONNX 模型，把两句措辞不同的话变成几乎一样的向量，至今仍像魔法。而工程的纪律，是确保这魔法**真的接通了**——而不是被一行导入 fallback 的代码悄悄短路掉。
