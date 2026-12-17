[English](https://github.com/cdkcyxws/runrill/wiki/Errors) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Errors-zh)

# Exceptions and failure codes

First identify where the error occurred. A rejected submission, a failed attempt and an interrupted wait have different consequences. Read the job state before submitting more work.

## Public exceptions

All eight specific exceptions below derive from `RunrillError`, which extends `Exception`. `ConfigurationError` and `InvalidPayload` also derive from `ValueError`. Catch the specific class first.

|Exception|Where it occurs|Response|
|---|---|---|
|`ConfigurationError`|Invalid route, shared queue configuration mismatch, incompatible job schema, connection settings, duplicate registration or scheduler definition conflict.|Compare effective settings and deployed definitions.|
|`InvalidPayload`|Unregistered task, malformed request, invalid JSON value or size/depth limit.|Check registration, arguments and serialization.|
|`IdempotencyConflict`|A retained key has a different request fingerprint.|Verify the original input, timing and redrive parent before retrying.|
|`QueueFull`|New work exceeds the target partition’s admission limit.|Throttle producers and inspect consumers. Keep the same key on retry.|
|`JobNotFound`|A well-formed job ID is absent when read or cancelled.|Check namespace, database, retention and possible data loss.|
|`JobCancelled`|`result()` sees terminal cancellation.|Stop waiting and reconcile any side effects.|
|`JobFailed`|`result()` sees terminal failure.|Read the sanitized code via `str(exc)` and inspect history.|
|`LeaseLost`|Progress write rejected after a cancellation request or loss of ownership.|Stop making changes under the stale attempt.|

## What the worker records

|Code|Meaning|
|---|---|
|`handler_error`|Handler or invocation error. A user-raised `TimeoutError` before the worker deadline also falls here.|
|`timeout`|Worker execution deadline expired.|
|`handler_cancelled`|The handler was cancelled independently of a committed job cancellation.|
|`invalid_payload`|Invalid body, missing registration, incompatible message data, `InvalidPayload` from the handler or an unencodable result.|
|`invalid_index`|Idempotency index missing or inconsistent at claim or recovery.|
|`lease_expired`|An expired attempt was recovered, or the recovery budget ran out.|

Only `handler_error` and `timeout` consume the ordinary retry budget. Completed attempts may also record `succeeded` or `cancelled`. A malformed stream entry can be quarantined as `bad_message` without a normal attempt. Raw handler exceptions are not sent back to callers.

## Other errors

- `TypeError` for a synchronous handler, incorrect context position or argument binding failure. `ValueError` for invalid IDs, time bounds, retry counts, progress, cursors, pagination or a nonfailed redrive parent.
- Built-in `TimeoutError` from waiting is local. redis-py connection, authentication, timeout and response errors can propagate independently of `RunrillError`. A missing response is not proof that the write failed.
- In `0.1.0rc2`, `job.result()` can keep retrying rejected credentials and eventually raise `TimeoutError`. A single `job.status()` read can help distinguish authentication failure from a job still in progress. The newer implementation propagates authentication and ACL failures encountered by `result()` or `watch()` and still retries transient disconnects. Cluster discovery can wrap the original access error in `RedisClusterException`.

[CLI reference](https://github.com/cdkcyxws/runrill/wiki/CLI) · [FAQ & troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) · [Source](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_model.py)
