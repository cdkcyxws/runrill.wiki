[English](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)

# Frequently asked questions

## Does the task have to report completion?

No. A normal return with a JSON-compatible value is enough. The worker commits the result while it owns the lease. Intermediate updates are optional. A successful task can have no progress or finish with the last update at 50%. Use `status()` or `result()` to determine completion. See [FastAPI](https://github.com/cdkcyxws/runrill/wiki/FastAPI).

## Why is nothing running?

|Observation|First checks|
|---|---|
|`scheduled` or `retry_wait` past the deadline|Check Redis time and free worker capacity. Workers promote due work. A periodic scheduler cannot replace a worker.|
|`queued` indefinitely|Check worker process health, Redis database, namespace and queue in both processes. Verify the producer did not create a random namespace on import.|
|`running` long after cancellation|Check whether the handler blocks the loop or suppresses cancellation. Inspect heartbeat warnings and worker capacity for recovery.|
|No recurring jobs|Start the scheduler separately. Check UTC, first occurrence, overlap, full partitions and consistent schedule IDs.|
|CLI reports `service_failed`|Check trusted module path, object type, dependencies, Redis access and shutdown deadline. Keep imports free of side effects.|

## Why did the job run twice?

Compare job IDs first. Different IDs suggest duplicate submissions, expired deduplication, periodic work or a redrive. For a single ID inspect `history()` for failed attempts and lease expiry. Preserve a business-level idempotency key across both paths. See [Reliability](https://github.com/cdkcyxws/runrill/wiki/Reliability).

## Why are updates missing?

A new attempt clears the snapshot. The event window holds only 100 entries. Persist the last processed revision per job and tolerate a jump to a snapshot. After the terminal retention period even the job may be gone. Save durable audit history separately.

## Can I change partitions on a live queue?

Existing metadata binds queue settings. Stop submissions, drain outstanding work and move to a fresh namespace. During the transition read old IDs through the old configuration. See [Production deployment](https://github.com/cdkcyxws/runrill/wiki/Deployment).

## Can I send a Python object or run blocking code?

Send JSON data or a reference that the registered handler can resolve. Keep CPU-heavy and blocking work off the event loop. An asyncio timeout cannot forcibly stop an external operation. Inspect [Task & enqueue](https://github.com/cdkcyxws/runrill/wiki/Tasks) and [Exceptions](https://github.com/cdkcyxws/runrill/wiki/Errors) for input and failure limits.

## What should a bug report contain?

Include package versions, topology, redacted configuration, state transitions, attempt reasons and a minimal reproduction. Remove credentials, task contents, tokens and private endpoints. [Issue tracker](https://github.com/cdkcyxws/runrill/issues)
