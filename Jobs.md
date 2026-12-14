[English](https://github.com/cdkcyxws/runrill/wiki/Jobs) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh)

# Inspect a job and follow progress

`Task.enqueue` and `Runrill.enqueue` return an immutable `Job[R]` handle with fields `app` and `id`. Save the ID and the queue settings. A second process can call `app.get_job(job_id: str) → Job[Any]` synchronously. Unlike direct `Job(app, id)` construction, it checks the ID format, queue and partition range. Neither performs an existence check until you read Redis.

IDs contain a queue name, a zero-based decimal partition and 32 lowercase hex digits separated by dots. Namespace is external to the ID. Do not treat IDs as authorization.

## Job methods

|Call|Result and behavior|
|---|---|
|`await job.status()`|`Status`, a string enum. See below.|
|`await job.result(timeout=None)`|Decoded result `R` on success. Wait indefinitely by default. A deadline in seconds raises built-in `TimeoutError` locally. Failure raises `JobFailed` and cancellation raises `JobCancelled`.|
|`await job.cancel()`|`True` for a cancellation accepted on a nonterminal job, including repeated requests while running. Immediate for waiting jobs. Running jobs receive a persistent request. Returns `False` for terminal jobs.|
|`await job.history()`|`list[dict]` of up to 100 completed attempts, oldest retained first. Fields are `attempt`, `fence`, `started`, `finished` (Redis Unix milliseconds) and `reason`. No record for a job cancelled before execution.|
|`await job.parent_id()`|Parent ID for a redrive, otherwise `None`.|
|`await job.progress()`|Latest `Progress` snapshot or `None`. Claiming a new attempt clears the snapshot. Revisions keep increasing across attempts.|
|`job.watch(after=0)`|Async iterator of `Progress`. Use `async for` directly. Cursor must be a nonnegative integer. Yields revisions strictly after the cursor and ends on terminal status.|

A missing or expired job raises `JobNotFound` on access. A waiting deadline does not cancel a job. During selected transient Redis errors, `result` and `watch` retry after 0.25 s. Bound the entire watch externally when needed, as in [First worker](https://github.com/cdkcyxws/runrill/wiki/Tutorial).

## Status

|Member|Value|Meaning|
|---|---|---|
|`SCHEDULED`|`scheduled`|Waiting for a future due time.|
|`QUEUED`|`queued`|Ready for a worker.|
|`RUNNING`|`running`|Claimed. A cancellation may be pending.|
|`RETRY_WAIT`|`retry_wait`|Waiting for a retry delay.|
|`SUCCEEDED`|`succeeded`|Terminal, result committed.|
|`FAILED`|`failed`|Terminal, reason code stored.|
|`CANCELLED`|`cancelled`|Terminal, cancellation committed.|

## TaskContext & Progress

`TaskContext` is an immutable object supplied by the worker. It carries `job_id: str`, `attempt: int` (starts at 1), `fence: int` (increments on claim) and an opaque `token: str`. Keep this token private. The read-only `cancelled: bool` reflects the local heartbeat signal. It may lag the Redis request. Allow cancellation to propagate after cleanup.

`await ctx.update_progress(percent: float, message: str = "", *, stage: str = "") → int`

- Returns the new revision. Percent accepts integers or floats from 0 to 100 inclusive, excluding bool. Message allows 256 characters and stage 64. Invalid fields raise `ValueError`. Cancelled requests or lost ownership can raise `LeaseLost`.
- Immutable `Progress(revision: int, attempt: int, percent: float, message: str, stage: str)` has five required fields. Revisions order updates. Percent can repeat or decrease. Neither completion nor retry inserts a synthetic percentage.
- Watch polls about every 0.1 s. Only the latest 100 events are kept. If the next revision is missing, it advances to the latest revision and yields the current snapshot if present. Ending a watch does not imply success. Read `result` separately.

## Dead letters

`await app.dead_letters(partition=0, *, offset=0, limit=50) → list[Job[Any]]` lists unexpired failed jobs in one partition, highest expiry score first. Use a valid partition, nonnegative offset and limit 1–100. Pages can shift as entries expire.

`await app.redrive(job_id, *, idempotency_key) → Job[Any]` requires a failed parent, a fresh nonempty key and a locally registered task. The new submission carries the parent ID and original payload. The parent stays failed. Repeating the same request returns the same child while both the failed parent and the redrive key are retained. Runrill reads the parent first. Once it expires, redrive raises `JobNotFound` even if the key still exists.

[Retries and recovery](https://github.com/cdkcyxws/runrill/wiki/Advanced) · [Exceptions](https://github.com/cdkcyxws/runrill/wiki/Errors) · [Source](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_app.py)
