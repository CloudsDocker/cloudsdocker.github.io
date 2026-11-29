---
title: "catchup=False Does Not Mean \"Don't Run\": Airflow Will Run the Latest Slot the Moment You Unpause"
header:
    image: /assets/images/bg_raw/BingWallpaper (9).jpg
date: 2026-11-24
tags:
 - airflow
 - data-engineering
 - production-readiness
 - cutover
permalink: /blogs/tech/en/airflow-catchup-false-still-runs-once
lang: en
layout: single
category: tech
---

# catchup=False Does Not Mean "Don't Run"

*Most people read `catchup=False` as "don't run anything I missed". What it actually means is "don't run everything I missed, run only the latest one, and do it right now".*

## What happened

Go-live night for a new pipeline: iLearn engagement data into Salesforce Education Cloud. The DAG had been deployed paused. The plan was careful: trigger one pilot run by hand, with a JSON config limited to one job and one study period, look at the result, then widen it.

The pilot was triggered from the UI with **"Unpause DAG on trigger"** ticked.

The first run that started was not the pilot. It was:

```
scheduled__2026-11-21T04:00:00+00:00
```

04:00 UTC is 15:00 in Sydney, one of the DAG's four cron slots (01:00, 08:00, 12:00, 15:00). It was evening, so 15:00 had already passed. That scheduled run had no config, so it took the default path and ran all seven jobs, writing to production Salesforce. The pilot sat in the queue behind it, because `max_active_runs=1`.

The DAG had `catchup=False`. Everyone in the room, me included, read that as "nothing will run until the next slot".

## What `catchup=False` actually does

The official docs say it directly ([Dag Runs, Catchup](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#catchup)):

> By default, missed scheduled run times between `start_date` and "now" are not backfilled when a Dag is activated … The timetable instead selects the **most recently applicable scheduled run time**.

And in the worked example: enable a `@daily` DAG at 6 AM, and the scheduler "creates a single Dag run for the most recent applicable tick … Because that `run_after` is already in the past, **the run can start immediately**."

The [Timetables page](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html) adds: "Catchup also applies when you pause a Dag for a period and then re-enable it."

So the rule is:

| Setting | On unpause, Airflow creates |
| --- | --- |
| `catchup=True` | One run for every missed slot since the last run (or since `start_date`) |
| `catchup=False` | **One** run, for the latest slot that has already passed |

Neither setting means zero.

## The source code says the same thing

This DAG used `MultipleCronTriggerTimetable`, which wraps one `CronTriggerTimetable` per cron. The repo pins Airflow 3.0.2. Here is `next_dagrun_info` from [`airflow/timetables/trigger.py` at 3.0.2](https://github.com/apache/airflow/blob/3.0.2/airflow-core/src/airflow/timetables/trigger.py), the `catchup=False` branch:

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

Walk through it for cutover night, unpaused at about 19:00 Sydney:

- `_align_to_prev(now)` is **today 15:00**. It is always a candidate.
- `last_automated_data_interval` is `None`, because there has never been a scheduled run.
- `restriction.earliest` is `start_date` (2026-01-01), so `_align_to_next(start_date)` is 1 January, 01:00.
- `max(today 15:00, 1 January)` is **today 15:00**. The run is created immediately.

For the second trigger that evening, `last_automated_data_interval` was 15:00, so the next candidate became tomorrow 01:00. That is later than today 15:00, so nothing was created. That's why the second unpause was quiet.

## What does not stop it

- **`run_immediately=False`.** The constructor accepts it, and the docstring says "wait to run until the next scheduled time". But the comment in the code above is explicit: *run immediately has no effect if there is restriction on earliest*. Any DAG with a `start_date` ignores it. An [open Airflow PR (#64162)](https://github.com/apache/airflow/pull/64162) describes exactly this: `run_immediately` "was silently ignored whenever `start_date` was set".
- **`max_active_runs=1`.** It limits concurrency. It doesn't stop the scheduled run being created. It just made the pilot wait.
- **Pausing again quickly.** The scheduler can create the run and start its first task within seconds of the unpause. You are racing it, and on cutover night we lost.

This is not new to Airflow 3. A [Stack Overflow question from 2021](https://stackoverflow.com/questions/67160748/how-do-i-stop-apache-airflow-running-a-task-the-first-time-when-i-unpause-it) asks the same thing, and the accepted answer is: "This is expected."

## What does stop it

**1. A `start_date` in the future (no code in the DAG, just the date).** In the code above, `_align_to_next(start_date)` is a candidate. If `start_date` is after the moment you unpause, that candidate wins `max()` and the first scheduled run waits for it. For a cutover, set it to the first slot you actually want to run unattended, in the PR that ships the DAG. Two caveats: don't compute it from `datetime.now()`, because it is evaluated on every parse; and check in a lower environment that a manual trigger is accepted before `start_date` on your Airflow version.

**2. Make a scheduled run with empty config harmless.** This is the one I'd rely on. Gate the first task that writes anything:

```python
from airflow.providers.standard.operators.python import ShortCircuitOperator
from airflow.sdk import Variable


def allow_write(dag_run, **_):
    if dag_run.run_type != "scheduled":
        return True  # manual runs carry an explicit conf
    return Variable.get("ilearn_scheduled_writes_enabled", default="false") == "true"


gate = ShortCircuitOperator(task_id="scheduled_write_gate", python_callable=allow_write)
```

The flag defaults to off. The manual pilot runs with its own JSON. After the initial load is checked, someone turns the flag on and the normal schedule starts writing. An accidental unpause becomes a skipped run instead of a production write. (This is illustrative; test it against your own DAG's trigger rules, because `ShortCircuitOperator` skips everything downstream by default.)

**3. Know which slot will fire before you click.** Before unpausing, find the latest cron slot that has passed and ask: "Am I OK with a run for that slot, with no config, starting right now?" If the answer is no, don't unpause yet.

## The line that matters

`catchup=False` is a statement about **how many** past runs you get, not **whether** you get one. The answer is one, now. Plan the cutover around that.

## Sources

- Apache Airflow docs, [Dag Runs: Catchup](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html#catchup)
- Apache Airflow docs, [Timetables: Catchup behavior](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html)
- Airflow 3.0.2 source, [`timetables/trigger.py`](https://github.com/apache/airflow/blob/3.0.2/airflow-core/src/airflow/timetables/trigger.py)
- apache/airflow [PR #64162, "Enhanced run_immediately functionality"](https://github.com/apache/airflow/pull/64162) (open)
- Stack Overflow, [How do I stop Apache Airflow running a task the first time when I unpause it?](https://stackoverflow.com/questions/67160748/how-do-i-stop-apache-airflow-running-a-task-the-first-time-when-i-unpause-it)

> 待验证 / 未想清楚：whether a manual trigger is accepted before a future `start_date` on Airflow 3.0.2. I haven't tested that option on our cluster.
