[English](https://github.com/cdkcyxws/runrill/wiki/Deployment) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh)

# Deploying Runrill

Runrill `0.1.0rc2` is a release candidate. Rehearse deployment, failover and recovery on an isolated Redis instance with the same topology, permissions and network paths you plan to use in production.

## Choose a Redis topology

Runrill reads authoritative job state from primaries. Choose a topology based on how you want to recover a failed primary and whether the workload needs sharding.

| Topology | How Runrill connects | What to verify before rollout |
| --- | --- | --- |
| Standalone | The URL points to a writable Redis primary. | Test persistence and restoration. If the endpoint changes, your deployment must direct clients to the replacement. |
| Sentinel | `sentinels` and `service_name` locate the current primary. The data URL still supplies database, authentication and TLS settings. | Test discovery and access to a promoted replica from each application network. Configure discovery credentials and TLS separately in `sentinel_options`. |
| Cluster | `cluster` enables slot routing from a seed address. Only database 0 is supported. | Every advertised node address must be reachable. Verify redirection during slot migration and access to newly promoted primaries. |

The compatibility tests covered CPython 3.11–3.15, redis-py 8.1.0 and 8.2.0, and Redis 7.2.17 and 8.12.2 across these topologies. Redis 7.4.12 was also tested. Coverage varies by combination. Verify the exact versions and Redis features your deployment uses.

## Place the processes

1. **Start workers with the full task registry.** Each process needs its own application, event loop and connections. Keep handler signatures, timeouts and retry policies consistent across workers. A worker that receives an unregistered task can fail the job.
2. **Verify a complete job before admitting traffic.** Submit a low-impact task, read its result and inspect its history from a separate process. Check both the Redis endpoint and the queue identity if the job cannot be found.
3. **Enable periodic schedules if needed.** Workers promote delayed jobs and retries. The separate [Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler) creates recurring jobs. Use identical schedule definitions across its instances. A scheduler alone cannot execute a job.

Run CPU-intensive work outside the event loop so handlers can yield to heartbeats. The concurrency setting applies to each worker process. Two workers with eight slots each can run up to 16 handlers at once. Check downstream connection limits before increasing concurrency.

## Size the queue and connections

| Setting | Default | Operational effect |
| --- | --- | --- |
| `partitions` | 4 | Fixed for the queue, from 1 to 256. Each partition keeps its keys in one Redis hash slot. Several partitions may share a primary. |
| `max_pending` | 100,000 per partition | Counts entries in the ready stream, including running jobs, plus delayed jobs and retries waiting for their due time. A new submission to a full partition raises `QueueFull` even if another partition has room. |
| `retention` | 86,400 seconds | Starts at a terminal state. Active jobs remain until resolved. Allow enough time to inspect failures and reconcile outcomes. |
| `max_connections` | 64 per pool | In Cluster this applies per node. Budget for all processes, concurrent Redis commands, status readers and heartbeat bursts. |
| `socket_connect_timeout` and `socket_timeout` | 3 and 5 seconds | Connection and command timeouts. Measure latency during failover as well as normal operation. |

Use a dedicated Redis deployment with `noeviction`. Estimate peak memory from active jobs, retained completions, indexes, history and progress, then allow room for replication and AOF rewrites. The JSON request envelope and result can each reach 256 KiB. A backlog limit alone cannot prevent memory exhaustion.

All participants must use the same `namespace`, `queue`, `partitions`, `retention` and `max_pending`. A different namespace or queue selects a different dataset. Incompatible settings for the same queue cause `ConfigurationError` at startup. See [Configuration](https://github.com/cdkcyxws/runrill/wiki/Configuration) for connection options.

## Protect the deployment

- Restrict Redis access to trusted processes. Scope each ACL user to the queue’s key prefix. Validate startup, execution, retries, progress, cleanup and recovery using the intended credentials. Startup may create consumer groups even for processes that only query jobs. Sentinel and Cluster discovery need additional permissions.
- Keep credentials in a secret manager or protected environment. Configure TLS for data nodes through the URL and `redis_options`. Keep certificate and hostname verification enabled. Test certificate rotation on both discovery and data connections.
- Restrict who can modify imported application modules, the directory selected by `--app-dir` and any stop file. Importing a module runs local Python code. Keep module initialization limited to configuration and registration.
- Authorize job access and redrives in your application. Redis stores arguments, results and progress as plaintext JSON. Exclude secrets and personal data from payloads, log messages and command-line arguments.

## Monitor, stop and migrate

Monitor queue depth and overdue work **per partition**. Compare pending entries with active leases before treating them as stuck. Track dead letters, renewal errors, Redis memory, replication lag and persistence failures. Use [Troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) to investigate symptoms and [Reliability](https://github.com/cdkcyxws/runrill/wiki/Reliability) to decide when a replay is safe.

For a planned shutdown, pause submissions and periodic scheduling. Leave workers running while you drain the intended backlog. Request shutdown by signal or through `--stop-file` in a controlled directory. Remove the file before restart. Workers allow 10 seconds by default for in-flight work before requesting cancellation. Allow extra time for connection cleanup in the process supervisor. In embedded services, wait for workers and schedulers to exit before calling `Runrill.aclose`. The caller remains responsible for any borrowed client.

For a partition change or incompatible data format, stop writes and drain delayed, retrying and running jobs. Save reconciliation records, switch to a new namespace, verify the complete job lifecycle, then resume traffic. Keep the old namespace accessible for outstanding queries. Never delete the configuration key to force a migration.

## Roll out a worker update or roll back

Keep the Redis endpoint, queue settings and task signatures compatible. Rehearse submissions and recovery with both versions on an isolated queue. Start a replacement, verify a complete job and request shutdown of the old worker. Wait for it to exit before removing it. Replace one group at a time and use the same sequence to roll back. Keep handlers available for all live jobs, including delayed jobs and retries.

In `0.1.0rc2`, an old worker can read a message just before stopping and leave it pending without having started the task. Other workers can recover it when the pending entry has been idle long enough. This can take about 30 seconds with the default settings, plus polling and queue load. The newer worker requeues unstarted deliveries during shutdown and preserves active leases. It uses `XPENDING` and `XRANGE` to scan recovery candidates. It deletes an exited worker’s consumer record only when it has recorded the exit and the pending count is zero. Forced stops can still require waiting for a lease to expire. Keep `XAUTOCLAIM` permission while any `0.1.0rc2` worker can run, including during rollback.

[Worker lifecycle](https://github.com/cdkcyxws/runrill/wiki/Worker) · [CLI](https://github.com/cdkcyxws/runrill/wiki/CLI) · [Wiki home](https://github.com/cdkcyxws/runrill/wiki)
