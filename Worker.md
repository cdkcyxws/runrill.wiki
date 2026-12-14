[English](https://github.com/cdkcyxws/runrill/wiki/Worker) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Worker-zh)

# Worker

Runrill `0.1.0rc2` · Python API

A worker executes registered async tasks for one application queue. It also promotes delayed jobs and retries, renews active leases and recovers unfinished work. One-off delays need a running worker. For recurring submissions, also run a [Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler).

## Constructor

`Worker(app, *, concurrency=8, poll_interval=0.05, shutdown_timeout=10, lease=30)`

Construction creates a worker without opening a Redis connection. All options after `app` are keyword-only. Invalid numeric values raise `ValueError`. Durations accept built-in `int` or `float` values in seconds. Booleans, infinities and NaN are invalid.

| Parameter | Default | Accepted values and effect |
| --- | --- | --- |
| `app` | Required | A `Runrill` instance with the handlers for this queue registered. Match the producer’s [queue configuration](https://github.com/cdkcyxws/runrill/wiki/Configuration). |
| `concurrency` | `8` | Built-in `int` from 1 through 1,024. Maximum concurrent executions across all partitions of this worker. Each worker process has its own limit. |
| `poll_interval` | `0.05` | Greater than 0 and at most 315,360,000. Idle wait after polling the partitions. A longer wait can delay pickup and recovery. |
| `shutdown_timeout` | `10` | Greater than 0 and at most 315,360,000. Shared grace period for in-flight executions after the processing loop exits. |
| `lease` | `30` | From 0.1 through 315,360,000. Redis ownership period, rounded to the nearest millisecond. Renewals allow an execution to outlast its initial lease. |

The instance exposes `app`, `concurrency`, `poll_interval` and `shutdown_timeout`. Set the handler’s execution deadline through the [task registration](https://github.com/cdkcyxws/runrill/wiki/Tasks) option `timeout`. The timeout on [Job.result](https://github.com/cdkcyxws/runrill/wiki/Jobs) controls how long the caller waits.

## Start and stop

| Method | Behavior and return value |
| --- | --- |
| `async Worker.run() -> None` | Starts the application if needed, then runs the consumption loop. Returns `None` after a normal shutdown. Keep the coroutine running while producers submit work. |
| `Worker.stop() -> None` | Synchronously requests shutdown, wakes an idle worker and returns `None`. Repeated calls are safe. The stop flag stays set, so create a new worker to restart. |

Request a stop, wait for `run()` to finish, then close the application once all its users have stopped. The caller owns the application lifecycle. A stop request leaves queued jobs available to other workers.

After the grace period, the worker requests cancellation of unfinished coroutines and abandons their pending result submissions. Unacknowledged work remains eligible for recovery. The worker waits for coroutine cleanup and makes a best-effort attempt to remove its consumer records where no entries are pending. A handler that suppresses `asyncio.CancelledError` or blocks the event loop can extend shutdown beyond the grace period. Use a process supervisor for a hard deadline. The [CLI](https://github.com/cdkcyxws/runrill/wiki/CLI) provides one for its child processes.

## Delivery and recovery

With capacity available, the worker polls partitions in round-robin order and prioritizes pending entries it has reclaimed. It uses Redis server time to promote due jobs and reclaim expired leases. When all slots are busy, this worker waits for capacity before scanning again. Allow for queueing, network latency and polling when choosing deadlines.

| Event | What happens |
| --- | --- |
| A worker claims a queued job | The attempt number and `fence` increase. A new token identifies the execution. The worker checks ownership, generation and lease expiry before writing progress or committing a result. |
| A long-running handler yields to the event loop | Heartbeats normally run every third of the lease period, capped at 0.5 seconds. A failed renewal is retried. Once ownership is rejected, the worker requests handler cancellation. |
| A running job receives a cancellation request | The next heartbeat that observes the request sets `TaskContext.cancelled`. The worker gives the handler up to the smaller of 0.1 seconds and a quarter of the lease before requesting coroutine cancellation. The stored cancellation request takes precedence at completion or recovery. |
| A process exits after reading a message | Another worker can reclaim the pending entry. A change of stream consumer alone cannot invalidate an active execution lease. |
| An execution lease expires | Recovery can requeue the job three times across its lifetime. A fourth expiry fails it with `lease_expired`, unless a cancellation or invalid index takes precedence. This counter is separate from handler retries. |

## Failures and observability

Startup can propagate `ConfigurationError` or Redis connection and command errors. During consumption, the worker logs Redis and OS errors and waits at least the larger of `poll_interval` and 0.1 seconds before checking again. Cancelling the `run()` coroutine triggers cleanup and can propagate `asyncio.CancelledError`.

| Job outcome | Handling |
| --- | --- |
| `handler_error` or `timeout` | Ordinary handler exceptions and execution deadline expiry qualify for the task’s configured retries. The delay doubles up to 86,400 seconds. A handler’s own `TimeoutError` before the deadline counts as `handler_error`. |
| `invalid_payload`, `invalid_index` or `handler_cancelled` | Invalid payloads or results, a broken idempotency link, or a handler that cancels itself bypass the handler retry policy. A persistent job cancellation takes precedence over a handler outcome. |
| Terminal failure | The job enters the partition’s dead-letter index. Result retrieval raises `JobFailed` with a reason code. A cancelled job raises `JobCancelled` instead. |

The `runrill.worker` logger records job IDs and attempt numbers at INFO. Repeated connection, renewal and rejected-commit warnings share a five-second rate limit per worker. Keep credentials out of queue names, arguments, results, progress and application logs.

Delivery is at least once within the retained Redis dataset. Make external effects idempotent, since a stale handler may already have acted before the queue rejects its result. See [Reliability](https://github.com/cdkcyxws/runrill/wiki/Reliability) and [Troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting).
