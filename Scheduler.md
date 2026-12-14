[English](https://github.com/cdkcyxws/runrill/wiki/Scheduler) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh)

# Scheduler

Runrill `0.1.0rc2` · Python API

A scheduler submits recurring jobs at fixed intervals or on a UTC cron schedule. A [Worker](https://github.com/cdkcyxws/runrill/wiki/Worker) executes them. For a single future submission, use `EnqueueOptions.delay` or `EnqueueOptions.run_at` with a worker. Those jobs need no recurring scheduler.

## Create a scheduler

`Scheduler(app, *, poll_interval=0.25)`

| Parameter | Default | Accepted values and effect |
| --- | --- | --- |
| `app` | Required | A `Runrill` instance. Register the handlers on this app before adding schedules. Workers serving the same queue need matching registrations. |
| `poll_interval` | `0.25` | Keyword-only wait in seconds after a pass over the registered schedules. Must be greater than 0 and at most 315,360,000. Invalid values raise `ValueError`. |

The constructor creates an instance with `app` and `poll_interval` attributes. Redis is contacted when the scheduler starts. Durations accept built-in `int` or `float` values. Booleans, infinities and NaN are invalid.

## Register a schedule

`Scheduler.add(schedule_id, name, args=(), kwargs=None, *, interval=None, cron=None, overlap="skip") -> None`

This synchronous method validates and snapshots the task request locally. It returns `None`. Choose exactly one timing option. The last three parameters are keyword-only.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `schedule_id` | Required | Stable string of 1–64 ASCII letters, digits, underscores or hyphens. Unique within this scheduler. The same ID in the same queue selects the same partition and stored schedule across instances. |
| `name` | Required | The registered task name as a string. Registration names follow the same character and length limits as schedule IDs. |
| `args` | `()` | Sequence of positional task arguments. Omit any injected `TaskContext`. |
| `kwargs` | `None` | Mapping of keyword task arguments with string keys. `None` means no keyword arguments. |
| `interval` | `None` | Seconds, greater than 0 and at most 315,360,000. Rounded to milliseconds with a minimum of 1 ms. The first due time is one interval after Redis initializes the schedule. |
| `cron` | `None` | UTC five-field expression of at most 64 characters. The first due time is the next matching whole minute. |
| `overlap` | `"skip"` | `"skip"` advances past a due occurrence if the preceding job is still queued, running or awaiting retry. `"allow"` permits a new submission while the previous job remains active. |

The encoded request includes the task name and both argument collections. The entire request must fit in 256 KiB of UTF-8 JSON. Use finite numbers and string object keys. The nesting check counts the request envelope at depth zero and rejects values deeper than 32. See [Tasks](https://github.com/cdkcyxws/runrill/wiki/Tasks).

### Supported cron grammar

Use five whitespace-separated fields in this order. Each field accepts `*`, a single integer, or `*/n`. A step starts at that field’s minimum. Numeric tokens use one or two ASCII digits. A leading zero is accepted.

| Field | Integer range | Step range |
| --- | --- | --- |
| Minute | 0–59 | 1–60 |
| Hour | 0–23 | 1–24 |
| Day of month | 1–31 | 1–31 |
| Month | 1–12 | 1–12 |
| Day of week | 0–6, Sunday is 0 | 1–7 |

At least one of day of month and day of week must be a literal `*`. A step of `*/1` still counts as a restriction for this check. The parser rejects impossible month/day combinations. Calendar matching accounts for leap years and skips months without the selected day.

Only UTC applies. There is no local daylight-saving adjustment. The grammar excludes a seconds field, a time-zone field, named months or weekdays, lists, ranges and macros.

## Run and stop

| Method | Behavior and return value |
| --- | --- |
| `async Scheduler.run() -> None` | Starts the application, checks the schedules in registration order, waits for `poll_interval`, then repeats. An empty scheduler waits for schedules or a stop request. Returns `None` on normal shutdown. |
| `Scheduler.stop() -> None` | Synchronously sets the stop flag and wakes the waiting loop. Returns `None`. The current Redis operation can still finish. Repeated calls are safe. Use a new scheduler to restart. |

Wait for the loop to finish before closing the application. Stopping the scheduler leaves already submitted jobs and stored schedule positions intact. A separate scheduler process can load the same definitions through the [CLI](https://github.com/cdkcyxws/runrill/wiki/CLI).

### Timing, concurrency and restarts

Redis server time determines when a job is due. Each schedule stores its configuration fingerprint, next due time and latest submitted job ID in its partition. On first initialization the scheduler records the next occurrence. An existing schedule resumes from its stored position. A poll that finds several missed occurrences combines them into one submission, subject to the overlap policy. Fixed intervals keep their original cadence. Polling and worker availability can delay actual execution.

Competing schedulers check the stored position and advance it in the same Redis operation as submission. A stale contender rereads the position on a later pass. When a partition reaches `max_pending`, the scheduler logs a warning and leaves the due time in place for another pass. Job execution still follows [at-least-once delivery](https://github.com/cdkcyxws/runrill/wiki/Reliability).

Use **identical definitions on every instance**. The fingerprint includes the task request, timing and overlap policy. To change a definition, stop all instances submitting the old definition and register a new ID. Removing a definition from a process leaves its Redis record in place. A stored schedule alone cannot submit jobs without a running scheduler that registers it.

## Errors

| When | Outcome |
| --- | --- |
| Registration | `ConfigurationError` for an invalid or duplicate ID, overlap policy, timing selection or cron expression. `ValueError` for invalid durations. `TypeError` for arguments that do not bind to the handler. `InvalidPayload` for an unknown task or invalid JSON request. |
| Startup or polling | Application configuration and startup failures propagate. A conflicting stored definition, invalid schedule position or cross-partition reference can raise `ConfigurationError` during `run()`. The conflict check happens when Redis is consulted. |
| Temporary outage after startup | The `runrill.scheduler` logger warns on Redis connection and timeout errors, `ClusterDownError`, `RedisClusterException`, `TryAgainError` and `OSError`. The scheduler checks the stored position again on a later pass. Other command errors can terminate the loop. |

For setup and diagnostics, see [Configuration](https://github.com/cdkcyxws/runrill/wiki/Configuration) and [Troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting).
