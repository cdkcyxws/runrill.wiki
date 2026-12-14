[English](https://github.com/cdkcyxws/runrill/wiki) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Home-zh)

# Runrill · Async tasks with Redis Streams

**0.1.0rc2** · Release candidate · Python 3.11+ · [PyPI](https://pypi.org/project/runrill/0.1.0rc2/) · [Source](https://github.com/cdkcyxws/runrill/tree/v0.1.0rc2)

Register an async function, enqueue JSON arguments and keep the job ID. A Worker runs the function and records its return value. **Completion is automatic.** Report progress only if callers need intermediate updates. Use the job status to decide when to stop polling.

## Start here

1. [Quickstart](https://github.com/cdkcyxws/runrill/wiki/Quickstart) — run a producer and a Worker together and check the result.
2. [First worker](https://github.com/cdkcyxws/runrill/wiki/Tutorial) — split the processes, follow progress and schedule recurring work.
3. [Retries and recovery](https://github.com/cdkcyxws/runrill/wiki/Advanced) — reproduce a failure, inspect retries, cancel a job and redrive a dead letter.
4. [FastAPI](https://github.com/cdkcyxws/runrill/wiki/FastAPI) — return HTTP 202, then query the job from a separate request.

## Python API

All 18 names below are exported by [`runrill`](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/__init__.py).

|Reference|Public names|
|---|---|
|[Runrill & Redis](https://github.com/cdkcyxws/runrill/wiki/Configuration)|`Runrill`|
|[Task & enqueue](https://github.com/cdkcyxws/runrill/wiki/Tasks)|`Task`, `EnqueueOptions`|
|[Job & progress](https://github.com/cdkcyxws/runrill/wiki/Jobs)|`Job`, `TaskContext`, `Progress`, `Status`|
|[Worker](https://github.com/cdkcyxws/runrill/wiki/Worker)|`Worker`|
|[Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler)|`Scheduler`|
|[Exceptions](https://github.com/cdkcyxws/runrill/wiki/Errors)|`RunrillError`, `ConfigurationError`, `InvalidPayload`, `IdempotencyConflict`, `QueueFull`, `JobNotFound`, `JobCancelled`, `JobFailed`, `LeaseLost`|

## Operate a queue

- [CLI reference](https://github.com/cdkcyxws/runrill/wiki/CLI) — service processes, status, dead letters and redrive.
- [Production deployment](https://github.com/cdkcyxws/runrill/wiki/Deployment) — select a Redis topology, plan capacity and shut down safely.
- [Reliability](https://github.com/cdkcyxws/runrill/wiki/Reliability) — understand leases, recovery and why side effects must be idempotent.
- [FAQ & troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) — diagnose stalled jobs, missing progress and duplicate execution.
