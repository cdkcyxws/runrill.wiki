[English](https://github.com/cdkcyxws/runrill/wiki/Tasks) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh)

# Register and submit work

The producer validates the registered task and binds its signature **before** writing. The worker looks up the name again locally. Deploy the same definitions to both. No function object travels through Redis.

## `Runrill.task` → decorator

`app.task(*, name=None, context=None, timeout=None, max_retries=0, retry_delay=1)`

Apply the returned decorator to an `async def` function to obtain a `Task`. Parentheses are required even without options. Registration is synchronous. A duplicate name raises `ConfigurationError`. Positional and keyword arguments are checked against the function signature, without runtime enforcement of business type hints.

|Option|Default|Rules|
|---|---|---|
|`name: str`|`None`|Defaults to the function name. Must match `[A-Za-z0-9_-]{1,64}`.|
|`context: bool`|`None`|Auto-detect `TaskContext` or string annotations `TaskContext` and `runrill.TaskContext`. True forces injection, False disables it. If injected, reserve the first positional slot. An identified annotation elsewhere is invalid in this mode.|
|`timeout: float`|`None`|No execution deadline by default. A positive value limits each attempt using asyncio cancellation.|
|`max_retries: int`|`0`|0–50 **additional** attempts for `handler_error` or `timeout`. Lease recovery is separate.|
|`retry_delay: float`|`1`|Initial delay. Rounded to milliseconds, minimum 1 ms. Doubles per retry up to 86400 seconds.|

Positive durations above accept built-in integers or floats up to 315360000 seconds, excluding booleans. The timeout is cooperative. Blocking the event loop also blocks heartbeats.

## `Task` and `Runrill.enqueue`

- `await task.enqueue(*args, **kwargs) → Job[R]` forwards **all** arguments as business input. Omit injected context. Even a keyword named `options` goes to the function.
- `await app.enqueue(name, args=(), kwargs=None, *, options=None) → Job[Any]` takes a registered name, a sequence converted to a list, a mapping copied to a dictionary and optional `EnqueueOptions`. Missing kwargs become an empty object. Choose this form for scheduling or idempotency.
- The decorator constructs `Task(app, fn, name, context, timeout, max_retries, retry_delay)` and registers it. Direct construction requires every argument and does not register. The object exposes `app`, `fn`, `name`, `signature`, `context`, `timeout`, `max_retries` and `retry_ms`. Calling the underlying coroutine directly bypasses queue handling.

## `EnqueueOptions(idempotency_key=None, delay=None, run_at=None)`

Immutable. Timing and key checks happen at use, so constructing the object alone does not validate a request.

|Field|Accepted value|
|---|---|
|`idempotency_key`|Optional string of 1–256 UTF-8 bytes. Scoped to namespace and queue. Omit for a fresh job.|
|`delay`|Relative seconds from Redis time. None or numeric zero means immediate. Otherwise use a positive duration as above, rounded up to milliseconds.|
|`run_at`|Timezone-aware datetime. Omit `delay` entirely, including zero. Past deadlines enqueue immediately.|

`timing() → tuple[int, int]` returns milliseconds and a relative flag. Absolute time uses Unix milliseconds rounded up and flag 0. Relative time uses flag 1, including `(0, 1)` for immediate submission.

The same key, serialized request, parent ID and timing return the existing job while retained, even after failure. A changed fingerprint raises `IdempotencyConflict`. Reusing a relative delay does not postpone the existing job. Use a new key for a new business operation. Full partitions reject new submissions with `QueueFull`.

## JSON contract

Use `None`, booleans, strings, integers, finite floats, lists and dictionaries with string keys. Convert dates, UUIDs, tuples inside data and custom objects yourself. Request envelope (name, args, kwargs) and result each have a 262144-byte maximum after compact UTF-8 encoding with sorted keys. Depth starts at 0 at the root and may not exceed 32, including the envelope. Invalid input raises `InvalidPayload`. An invalid return value fails the job.

[Retries and recovery](https://github.com/cdkcyxws/runrill/wiki/Advanced) · [Job & progress](https://github.com/cdkcyxws/runrill/wiki/Jobs) · [Exceptions](https://github.com/cdkcyxws/runrill/wiki/Errors) · [Source](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_app.py)
