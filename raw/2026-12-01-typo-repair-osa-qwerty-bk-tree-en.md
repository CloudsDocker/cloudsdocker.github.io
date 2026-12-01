---
title: "How One Typo in produciton Bypassed a Four-Tier AI Router: Post-Mortem, QWERTY-Weighted OSA, and BK-Tree First Principles"
header:
    image: /assets/images/bg_raw/BingWallpaper (16).jpg
date: 2026-12-01
tags:
 - llmops
 - architecture
 - algorithms
 - deep-dive
permalink: /blogs/tech/en/typo-repair-osa-qwerty-bk-tree
lang: en
layout: single
category: tech
---
> Ludwig Wittgenstein wrote in the *Tractatus Logico-Philosophicus*: *"What can be said at all can be said clearly, and what we cannot talk about we must pass over in silence."*

# How One Typo in `produciton` Bypassed a Four-Tier AI Router: Post-Mortem, QWERTY-Weighted OSA, and BK-Tree First Principles

*Tracing a 2193 ms false `Out of scope` response down to deterministic boundaries, keyboard-aware Optimal String Alignment, and why weighted edit distances silently break BK-Trees.*

---

While testing ChatDIT locally against our Airflow and dbt codebase today, I typed a slightly fat-fingered request into the chat box:

```text
to list the acender dag run in produciton today

Understood as : Out of scope
Routed by     : Fallback
Took          : 2193 ms
Answer        : That is outside the indexed platform code, credentials, and tickets.
```

Our read-only `mq-ops` MCP server was right next door, and the Ascender DAG was already indexed. Yet the request burned **2193 ms** falling through all four routing tiers only to declare itself out of scope.

Digging through the trace exposed not an LLM reasoning flaw, but three tiny deterministic cracks aligning at once. Even better, upgrading our 36-line lexical cleaner from heuristics to **QWERTY-weighted Damerau-Levenshtein (OSA)** immediately tripped a classic threshold failure in `pytest`—one that turns out to be the cleanest lesson in search algorithms and metric spaces.

Here is the pedagogical path through the fix and the math underneath it:

- **Never spend LLM latency fixing character noise**: Tier 0.5 lexical repair protects domain identifiers so Tier 1 rules catch them in under 1 ms.
- **`OSA("CA", "ABC") = 3 > 1 + 1`**: Why weighted Optimal String Alignment violates the triangle inequality and quietly drops recall inside a BK-Tree.
- **The line between `0.78` and `0.82`**: Why a failing negative test (`dairy` turned into `daily`) proved physical key distance actually works.

---

## 1. The Post-Mortem: Four Deterministic Cracks

Tracing `"to list the acender dag run in produciton today"` line by line uncovered four concrete failures:

1. **Missing vocabulary entry**: `normalise.py` knew `ascender` but not `production`, letting `produciton` slip unchanged into downstream entity matching.
2. **Follow-up-only rule guard**: In `router/__init__.py`, Tier 1 only routed to `DAG_STATUS` when `not dags and context_dags` (pronoun follow-ups). Naming a DAG explicitly alongside `dag run` fell straight past Tier 1.
3. **Missing capability boundary on environment**: Even after matching `production`, `mq-ops` connects over `kubectl` strictly to `nonprod-eks-dev` (`360uat1` and `uat1`). Passing `prd`/`production` raw would synthesize a bogus `airflow3-prd` namespace and crash.
4. **Dotenv test bleed in `conftest.py`**: `os.environ.pop("CHATDIT_AIRFLOW_BRIDGE", None)` let `settings.py`'s `setdefault` reload the developer's local `.env` bridge, causing offline unit tests to hit live EKS clusters.

> 📌 **Architecture Principle**: When a user asks for `production` on a tool scoped to non-prod clusters, the right move is neither an opaque failure nor guessing—route deterministically at Tier 1 and emit an explicit capability boundary citing `360uat1` and `uat1`.

After landing the fixes and setting explicit `Australia/Sydney` day filtering (`2026-11-30T21:00:00+00:00` is `08:00 AEDT` on Dec 1 in Sydney):

| Query | Tier & Latency | Verified Output |
| :--- | :--- | :--- |
| `to list the acender dag run in produciton today` | Tier 1 (`4.86 ms`) | Refuses to guess; explains `mq-ops` covers non-prod (`360uat1` / `uat1`) only |
| `list sync_ascender_staff_to_salesforce_ec dag runs in 360uat1 today` | Tier 1 (`0.34 ms`) | Calls live `mq-ops`; returns `scheduled__2026-11-30T21:00:00+00:00: failed (started 2026-12-01 08:00 AEDT)` |

---

## 2. Why Not Let Embeddings or SLMs Absorb Typos?

Engineers building AI routers often push spelling resilience down to the Bi-Encoder (Tier 2) or Small Language Model (Tier 3). That trades cheap determinism for expensive fragility:

| Approach | Engine | Latency | Internal OOV Words (`ascender` / `ilearn`) | Right Role |
| :--- | :--- | :--- | :--- | :--- |
| **Old Heuristic (`SequenceMatcher + sorted`)** | Contiguous LCS + sorted anagram check | `< 50 us` | Rescues `sycn`, but wrongly rewrites gibberish `cnsy` to `sync` | Legacy baseline |
| **QWERTY-Weighted OSA + Pre-Buckets** | Physical 2D key distance + 4-op DP | `< 50 us` | Repairs adjacent fat-fingers (`synv -> sync`) while sparing real words (`dairy`) | **Tier 0.5 Lexical Gate** |
| **Bi-Encoder / SLM End-to-End** | Embedding cosine / autoregressive LLM | `10 ms ~ 1500 ms` | Domain names outside general pretraining suffer sharp cosine drop on typos | **Tier 2/3 Semantic Routing** |

Embeddings excel at paraphrasing (`"which keys need rotation soon"`). They are poor character correctors for internal codebase identifiers. Spend 40 microseconds normalizing the surface tokens once so every tier downstream sees clean vocabulary.

---

## 3. QWERTY-Weighted OSA and the Live `dairy` Failure

### 1. Eliminating the First-Match Prefix Bug

The original loop returned on the first sorted `_VOCAB` candidate crossing `0.8`. With prefix siblings (`table` / `tables`, `expire` / `expired` / `expiring`), `"table"` precedes `"tables"` lexicographically. Feeding `"tablse"` scored `0.909` against `"table"` first and returned early, starving the true transposition match `"tables"`.

### 2. Staggered Keyboard Geometry + Four-Operation DP

In `chatdit/router/normalise.py`, substitution cost now models physical staggered ANSI QWERTY coordinates (`+0.25u` on row 2, `+0.75u` on row 3):

```python
def keyboard_sub_cost(a: str, b: str) -> float:
    if a == b:
        return 0.0
    pa, pb = _QWERTY_POS.get(a), _QWERTY_POS.get(b)
    if pa is None or pb is None:
        return 1.0
    dist = math.hypot(pa[0] - pb[0], pa[1] - pb[1])
    return min(1.0, 0.25 + 0.30 * dist)
```

In `"saflesfofce"`, `f` sits directly beneath `r` (`1.03u` away, substitution cost **`0.559`**), whereas `q` to `m` across the board pays the full **`1.0`**. Combined with an adjacent transposition transition (`_TRANSPOSITION_COST = 0.65`) and pre-sorted `_BUCKETS` keyed by first letter (`argmin` / best score across the entire bucket), determinism survives `PYTHONHASHSEED` randomization.

### 3. The Cutoff Boundary `pytest` Caught Immediately

> 🩸 **Hard-Won Warning**: With an initial `_CUTOFF = 0.78`, our negative test suite immediately failed: `normalise("... dairy")` silently rewrote `"dairy"` into `"daily"`.

The math explains why in five seconds:
- `'r'` at `(3.0, 0)` and `'l'` at `(8.25, 1)` are far apart on QWERTY, so substitution cost is `1.0`.
- On a 5-letter word, $1 - 1.0 / 5 = 0.80 \ge 0.78$—triggering a false rewrite on a valid English noun.

Raising `_CUTOFF` to **`0.82`** draws a razor-clean line across real keyboard physics:
- **`dairy` vs `daily`**: distant substitution (`1.0`) scores `0.80 < 0.82` -> preserved intact;
- **`dauly` vs `daily`**: adjacent `'u'` beside `'i'` (`0.55`) scores `0.89 >= 0.82` -> repaired cleanly;
- **`synv` vs `sync`**: adjacent `'v'` beside `'c'` (`0.55`) scores `0.8625 >= 0.82` -> repaired even at length 4, while unrelated `syna` (`0.75`) stays untouched.

---

## 4. Deep Dive: Why Weighted OSA Breaks BK-Trees

When a vocabulary grows from 25 triggers to 100,000 table names, linear scanning fails and engineers reach for a **BK-Tree (Burkhard-Keller Tree)**. Yet plugging weighted OSA straight into a BK-Tree creates a silent recall bug.

### 1. OSA vs. True Damerau-Levenshtein (Lowrance-Wagner)

**OSA forbids editing any substring more than once.** Take `source = "CA"` and `target = "ABC"` under unit costs:
- **True Damerau-Levenshtein**: swap `CA -> AC` (`1`), then insert `B` inside the swapped pair -> `ABC` (`1`), total = **`2`**.
- **OSA DP**: `dp[i-2][j-2]` only inspects the immediately adjacent character pair; `'B'` sits between `'A'` and `'C'`, blocking the lookback transition, so OSA computes **`3`**.

This breaks the **Triangle Inequality**:

$$\text{OSA}(\text{"CA"}, \text{"AC"}) = 1,\quad \text{OSA}(\text{"AC"}, \text{"ABC"}) = 1,\quad \text{OSA}(\text{"CA"}, \text{"ABC"}) = 3 > 1 + 1$$

### 2. Why BK-Tree Pruning Collapses Without It

A BK-Tree stores each child $v$ under parent $u$ on an edge labeled $e = d(u, v)$. Searching query $q$ within radius $k$ evaluates $d = d(u, q)$ and visits only child edges where $e \in [d - k, d + k]$. That bound holds purely because of the triangle inequality ($e \le d + d(q, v) \le d + k$ and $d \le e + d(v, q) \le e + k$).

Violating the triangle inequality (via OSA or asymmetric weighted substitutions) causes valid matches inside radius $k$ to be pruned away undetected—and at $k \ge 2$ on short English words, standard BK-Tree pruning already degrades rapidly anyway.

### 3. The Production Two-Stage Funnel

| Scale | Pattern | Why It Works |
| :--- | :--- | :--- |
| **Small trigger vocab (`< 500` words)** | First-letter pre-buckets + length filter + Weighted OSA + `argmax` | Zero metric-axiom hazard; microsecond execution |
| **Large catalogs (`10k ~ 1M` terms)** | **Stage 1**: Metric-clean Levenshtein BK-Tree or SymSpell ($O(1)$ delete-index)<br>**Stage 2**: Weighted OSA + frequency rerank on Top-K | Guarantees zero false-negative pruning in Stage 1, keyboard precision in Stage 2 |

---

## 5. 🧭 Elevation & Principles

* **Generalize — Filter Noise Before Buying Intelligence**
  * Keep lexical cleanup and environment boundaries out of LLM prompts; deterministic gates at Tier 0.5 let cheap rules carry the load while reserving neural models for true semantic ambiguity.
* **Generalize — Verify Index Axioms Before Optimizing**
  * Every pruning structure relies on a mathematical contract (triangle inequality for BK-Trees, metric properties for ANN indexes). When your scoring function breaks that contract, split retrieval into metric candidate generation plus arbitrary weighted reranking.

---

## 6. What You Can Do Today

1. **Audit your router entry point**: Ensure internal domain nouns (`ascender`, `ilearn`, service slugs) are normalized in microseconds *after* secret guardrails and *before* regex/embedding routing, keeping the vocab small enough to avoid noun collisions.
2. **Pair every typo fix test with equal-length English neighbors**: Verify `"dairy"` stays `"dairy"`, all-caps `SQL`/`UAT` stay untouched, and prefix siblings (`tablse -> tables`) use `argmax` instead of early return.
3. **Normalize `"today"` against the business timezone**: Never slice production/UAT daily batch schedules using raw UTC dates when jobs fire at local morning hours (`Australia/Sydney`).

*Resilient AI systems do not ask language models to guess through mud; they place deterministic filters in front of the mud first.*
