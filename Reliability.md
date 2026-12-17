[English](https://github.com/cdkcyxws/runrill/wiki/Reliability) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh)

# Delivery, failure and recovery

Runrill `0.1.0rc2` provides **at-least-once delivery within the retained Redis dataset**. A job can run more than once if a worker loses its lease or crashes before committing the result. The queue cannot guarantee that an external operation happens exactly once.

Consider a worker that sends a payment request and crashes after the provider accepts it. A replacement worker can see an unfinished job and send the request again. Give the payment provider a durable business identifier that stays the same across attempts and redrives. Record the outcome outside Redis so you can reconcile an uncertain response.

## What happens to one job

| Stage | What Redis records | What a failure means |
| --- | --- | --- |
| Submission | A single partition script writes the job and any idempotency mapping, and makes the job available in the ready stream or schedules it for later. | A lost reply can leave a committed job. Look up its ID or repeat the identical keyed request. |
| Delivery | The consumer group adds the stream entry to its pending entries list. | If the worker dies before acquiring a lease, another worker can reclaim the entry. Merely reading it does not count as an execution attempt. |
| Execution | A successful claim changes `queued` to `running`, increments the attempt and fence, and assigns an owner, a random token and a deadline. | Heartbeats extend the lease. A worker that cannot renew may lose ownership even while its handler is still running. |
| Completion | One partition script checks ownership, records the outcome, and acknowledges and removes the original entry. A retry records the next due time in the same transition. | A repeated completion from the old attempt cannot overwrite the committed state in the current dataset. |

Jobs waiting for their first due time are `scheduled`. Jobs waiting after a retryable failure are in `retry_wait`. Workers move both to `queued` when the Redis server clock reaches the due time. A due time is the earliest point of eligibility. Worker availability, backlog and polling affect actual start time. There is no global FIFO order across partitions.

## Why an old worker cannot commit

Stream delivery and execution ownership are separate. In `0.1.0rc2`, `XAUTOCLAIM` can move a pending entry to another consumer while the original worker still has a valid lease. The newer worker scans idle entries with `XPENDING` and reads them with `XRANGE` without transferring ownership during the scan. An idle pending entry alone is insufficient evidence that a job is abandoned.

Renewals, progress updates and completion must match the running job’s stream ID, generation, owner, token and fence. The lease must still be valid according to Redis time. Once the deadline passes, stale writes are rejected even before recovery runs. Progress updates after lease loss or a cancellation request raise `LeaseLost`.

The default lease is 30 seconds. Workers check for expired leases and pending entries as capacity becomes available. A busy or disconnected worker can delay recovery. The lease duration is not a deadline for a replacement to start.

## Which events cause another attempt?

| Event | Outcome |
| --- | --- |
| Handler error or execution timeout | `max_retries` allows 0–50 extra attempts, default 0. The first retry waits `retry_delay`, default 1 second. The delay doubles up to 86,400 seconds. Exhaustion ends in `failed`. |
| Expired execution lease | An otherwise valid job can be requeued up to three times for lease loss, independently of handler retries. The fourth expiry ends in `failed` with `lease_expired`. |
| Caller stops waiting | A timeout in `Job.result` stops that wait. The job continues, and the caller can query it later. |
| Cancellation | A queued, scheduled or retrying job becomes `cancelled` immediately. A running job receives a persistent request. If that request wins the race with completion, the attempt cannot commit success. Completed effects remain in place. |
| Invalid payload or broken idempotency index | `invalid_payload` and `invalid_index` do not consume the normal handler retry budget. Investigate the task registry, data or index before redriving. |

`TaskContext.attempt` counts actual claims. It can exceed one plus `max_retries` because recovery has its own budget. Use [Jobs](https://github.com/cdkcyxws/runrill/wiki/Jobs) to inspect status, history and progress.

## Recover after a missing reply

1. **Check the original job.** Use the original namespace, queue and job ID. During a temporary disconnect, `Job.result` and `Job.watch` retry certain transient Redis errors. A caller’s wait timeout still applies.
2. **If the ID is unknown, reuse the original key.** A queue-scoped `idempotency_key` of 1–256 UTF-8 bytes binds the task, arguments and timing. Repeating the same request while its mapping exists returns the original job. Changing the input or timing raises `IdempotencyConflict`. A fresh key or an unkeyed submission can create a second job.
3. **Reconcile before repeating an external effect.** If the key has expired or the dataset may have rolled back, compare durable business records with the external service. Use conditional writes, downstream idempotency or a transactional outbox where appropriate.

## Inspect and redrive failures

A failed job appears in its partition’s dead-letter index. Read `Runrill.dead_letters` one partition at a time. Check the failure category and `Job.history`, verify downstream effects, and fix the cause before redriving. Malformed stream messages are quarantined separately from failed jobs.

Only a retained `failed` job can be redriven. `Runrill.redrive` creates a new job with a fresh idempotency key and links it to the original through `Job.parent_id`. Reuse the new key if that redrive request itself must be repeated. The original remains failed and its history is preserved until expiry. Restrict this operation to trusted operators.

The default terminal retention period is 86,400 seconds. Each job keeps up to 100 completed attempts and 100 progress events. A progress cursor that falls behind that window falls back to the latest available snapshot. Save audit records independently. `JobNotFound` may mean the job expired.

## Plan for Redis failures

Lua serializes state changes within one partition. A script error can leave earlier writes in place. For permission failures, memory pressure or suspected index corruption, pause writes, preserve the evidence and reconcile before resuming. Avoid manually trimming streams, clearing pending entries or editing job keys.

Failover and persistence rollback can lose acknowledged writes or expose old leases again. Replication acknowledgments cannot eliminate this risk. Choose persistence and backup settings for your acceptable loss window, rehearse restores and keep an independent record of business work. Runrill cannot reconstruct a lost Redis dataset.

[Deployment](https://github.com/cdkcyxws/runrill/wiki/Deployment) · [Worker](https://github.com/cdkcyxws/runrill/wiki/Worker) · [Troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) · [Wiki home](https://github.com/cdkcyxws/runrill/wiki)
