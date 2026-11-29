---
title: "catchup=False 不等于「不跑」：一 Unpause，Airflow 就会立刻补跑最近一档"
header:
    image: /assets/images/bg_raw/BingWallpaper (9).jpg
date: 2026-11-24
tags:
 - airflow
 - data-engineering
 - production-readiness
 - cutover
permalink: /blogs/tech/zh/airflow-catchup-false-still-runs-once
lang: zh
layout: single
category: tech
---

# catchup=False 不等于「不跑」

*大多数人把 `catchup=False` 读成「错过的都不跑」。它真正的意思是「错过的不全跑，只跑最近一档，而且马上跑」。*

## 当晚发生了什么

一条新管线上线：把 iLearn 的学习行为数据同步到 Salesforce Education Cloud。DAG 部署时是暂停状态。计划很稳：先手动触发一次试点，JSON 里只放一个 job、一个学期，看完结果再放开。

试点是在网页上触发的，勾了 **「Unpause DAG on trigger」**。

先跑起来的不是试点，而是这一条：

```
scheduled__2026-11-21T04:00:00+00:00
```

04:00 UTC 是悉尼时间 15:00，是这个 DAG 四个定点之一（01:00、08:00、12:00、15:00）。当时已经是晚上，15:00 早就过了。这条定时 run 不带 config，走默认路径，七个 job 全跑，直接写进了生产 Salesforce。试点因为 `max_active_runs=1`，只能排在它后面。

这个 DAG 设的是 `catchup=False`。当时在场的人，包括我，都以为「下一个正点之前什么都不会跑」。

## `catchup=False` 实际做了什么

官方文档写得很直白（[Dag Runs: Catchup](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#catchup)）：

> By default, missed scheduled run times between `start_date` and "now" are not backfilled when a Dag is activated … The timetable instead selects the **most recently applicable scheduled run time**.

文档里的例子：早上 6 点启用一个 `@daily` 的 DAG，调度器会「为最近一个适用的时间点建一条 Dag run……因为它的 `run_after` 已经过去了，**这条 run 可以马上开始**」。

[Timetables 页面](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html)还补了一句：暂停一段时间再重新启用，同样适用这条规则。

所以规则是：

| 设置 | Unpause 时，Airflow 会建 |
| --- | --- |
| `catchup=True` | 自上次 run（或 `start_date`）以来，每个错过的档各一条 |
| `catchup=False` | **一条**，就是最近一个已经过点的档 |

两个设置都不是零。

## 源码说的是同一件事

这个 DAG 用的是 `MultipleCronTriggerTimetable`，每个 cron 底下各包一个 `CronTriggerTimetable`。仓库锁定的版本是 Airflow 3.0.2。下面是 [3.0.2 的 `airflow/timetables/trigger.py`](https://github.com/apache/airflow/blob/3.0.2/airflow-core/src/airflow/timetables/trigger.py) 里 `next_dagrun_info` 的 `catchup=False` 分支：

```python
start_time_candidates = [self._align_to_prev(coerce_datetime(utcnow()))]
if last_automated_data_interval is not None:
    start_time_candidates.append(self._get_next(last_automated_data_interval.end))
elif restriction.earliest is None:
    # Run immediately has no effect if there is restriction on earliest
    start_time_candidates.append(self._calc_first_run())
if restriction.earliest is not None:
    start_time_candidates.append(self._align_to_next(restriction.earliest))
next_start_time = max(start_time_candidates)
```

套到上线当晚（悉尼时间大约 19:00 unpause）：

- `_align_to_prev(now)` 是**今天 15:00**。它永远是候选之一。
- `last_automated_data_interval` 是 `None`，因为从来没有过定时 run。
- `restriction.earliest` 就是 `start_date`（2026-01-01），所以 `_align_to_next(start_date)` 是 1 月 1 日 01:00。
- `max(今天 15:00, 1 月 1 日)` 等于**今天 15:00**，于是立刻建出这条 run。

当晚第二次触发时，`last_automated_data_interval` 已经是 15:00，下一个候选变成明天 01:00，比今天 15:00 晚，所以什么都没建。这就是为什么第二次 unpause 很安静。

## 这些拦不住它

- **`run_immediately=False`。** 构造函数接受这个参数，文档也写着「等到下一个未来的时间点再跑」。但上面代码里的注释写得很清楚：*只要有 earliest 限制，run immediately 就不生效*。凡是设了 `start_date` 的 DAG，它都被忽略。Airflow 社区有一个[还没合并的 PR（#64162）](https://github.com/apache/airflow/pull/64162)，原话是：只要设了 `start_date`，`run_immediately` 就被悄悄忽略。
- **`max_active_runs=1`。** 它只限制并发，不阻止定时 run 被建出来。它只是让试点多等了一会。
- **马上再 pause。** unpause 之后几秒内，调度器就可能建出 run 并开始第一个 task。这是在跟调度器赛跑，上线当晚我们输了。

这不是 Airflow 3 才有的问题。[2021 年 Stack Overflow 上的一个问题](https://stackoverflow.com/questions/67160748/how-do-i-stop-apache-airflow-running-a-task-the-first-time-when-i-unpause-it)问的就是这件事，被采纳的回答是：「This is expected.」

## 这些能拦住它

**1. 把 `start_date` 设在未来。** DAG 代码不用改，只改日期。上面源码里 `_align_to_next(start_date)` 也是候选。如果 `start_date` 晚于你 unpause 的时刻，它会在 `max()` 里胜出，第一条定时 run 就会等到那个时间。上线时把它设成你真正希望无人值守开始跑的第一档，跟发布 DAG 的 PR 一起提交。两个注意点：不要用 `datetime.now()` 算，因为每次解析 DAG 都会重新算；另外先在低环境确认，在你的 Airflow 版本上，`start_date` 之前的手动触发会不会被接受。

**2. 让不带 config 的定时 run 什么都不写。** 这是我最信得过的一条。在第一个会写数据的 task 前面加一道门：

```python
from airflow.providers.standard.operators.python import ShortCircuitOperator
from airflow.sdk import Variable


def allow_write(dag_run, **_):
    if dag_run.run_type != "scheduled":
        return True  # manual runs carry an explicit conf
    return Variable.get("ilearn_scheduled_writes_enabled", default="false") == "true"


gate = ShortCircuitOperator(task_id="scheduled_write_gate", python_callable=allow_write)
```

开关默认是关的。手动试点带着自己的 JSON 照常跑。初始化核对完以后，有人把开关打开，正常的定时调度才开始写。这样一次误操作的 unpause，结果只是一条被跳过的 run，而不是一次生产写入。（这段代码是示意，要放到你自己的 DAG 里按 trigger rule 测一下，因为 `ShortCircuitOperator` 默认会跳过下游全部 task。）

**3. 点按钮之前，先知道哪一档会被触发。** unpause 前，先找出最近一个已经过点的 cron 档，然后问自己：「这一档，不带 config，现在马上开始跑，我能接受吗？」答案是不能，就先别 unpause。

## 记住这一句

`catchup=False` 决定的是补**几条**，不是补**不补**。答案是一条，而且是现在。上线计划要围绕这一点来排。

## 参考资料

- Apache Airflow 官方文档，[Dag Runs: Catchup](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#catchup)
- Apache Airflow 官方文档，[Timetables: Catchup behavior](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html)
- Airflow 3.0.2 源码，[`timetables/trigger.py`](https://github.com/apache/airflow/blob/3.0.2/airflow-core/src/airflow/timetables/trigger.py)
- apache/airflow [PR #64162「Enhanced run_immediately functionality」](https://github.com/apache/airflow/pull/64162)（未合并）
- Stack Overflow，[How do I stop Apache Airflow running a task the first time when I unpause it?](https://stackoverflow.com/questions/67160748/how-do-i-stop-apache-airflow-running-a-task-the-first-time-when-i-unpause-it)

> 待验证 / 未想清楚：在 Airflow 3.0.2 上，`start_date` 还没到的时候，手动触发会不会被接受。这一条我还没在我们的集群上试过。
