[English](https://github.com/cdkcyxws/runrill/wiki/Configuration) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Configuration-zh)

# Runrill · Queue and connection reference

One `Runrill` instance represents one logical queue. Import public names from `runrill`. Only `url` may be positional. All other constructor arguments are keyword-only. Times are in seconds unless marked otherwise.

## Constructor

|Parameter|Default|Meaning and validation|
|---|---|---|
|`url: str`|`redis://localhost:6379/0`|Data connection URL, parsed by redis-py. Use `redis://` for plaintext connections and `rediss://` for TLS. Ignored with `client`.|
|`namespace: str`|`"default"`|Isolation prefix. Use separate values for separate environments.|
|`queue: str`|`"default"`|Queue name embedded in every job ID.|
|`partitions: int`|`4`|1–256. Determines routing and the number of ready streams.|
|`retention: float`|`86400`|Terminal retention for the job, history, progress events and linked idempotency entry. Positive, at most 315360000. Converted to milliseconds with Python `round` (ties to even), minimum 1 ms.|
|`max_pending: int`|`100000`|1–1,000,000,000 **per partition**. Admission counts ready stream entries (including running jobs still on the stream) plus scheduled and retry-wait entries.|
|`cluster: bool`|`False`|Create an async RedisCluster, DB 0 only.|
|`sentinels`|`None`|Nonempty sequence of (host, port) pairs. Requires service name and excludes cluster mode.|
|`service_name: str`|`None`|Monitored primary name. Only valid with Sentinel nodes.|
|`client`|`None`|Borrow an async Redis or RedisCluster primary client. The caller configures and closes it.|
|`redis_options`|`None`|Mapping for the data client. Values parsed from the URL take precedence.|
|`sentinel_options`|`None`|Separate mapping for discovery connections. Requires Sentinel nodes.|

Namespace, queue, task name and schedule ID each match `[A-Za-z0-9_-]{1,64}`. On first start Redis stores a configuration marker. All clients of the same namespace and queue must agree on schema, partition count, retention in milliseconds and pending limit. Changing one in place can raise `ConfigurationError` even when the queue is empty. Use a new namespace and drain the old queue.

## Connection defaults

The following defaults apply independently to data and Sentinel clients created by Runrill. Other options are forwarded to redis-py. Redis-py may reject unsupported combinations. Do not supply credentials in examples or logs.

|Option|Default|Constraint|
|---|---|---|
|`socket_connect_timeout` / `socket_timeout`|`3` / `5`|Finite positive numbers for connect and socket operations respectively.|
|`max_connections`|`64`|Pool option, distinct from worker concurrency.|
|`retry`|`Retry(NoBackoff(), 0)`|Default retry policy. Cluster redirections can still occur.|
|`protocol`|`2`|Required even on borrowed clients.|
|`decode_responses` / `legacy_responses` / `encoding`|`False` / `True` / `"utf-8"`|Required effective values. Keep byte responses.|

- Runrill rejects `connection_class`, `connection_pool`, `read_from_replicas` and `load_balancing_strategy` keys even when set to false. The TLS URL form is handled separately.
- With Sentinel, discovery supplies the primary address. The URL host and port are discarded. Configure discovery credentials and TLS separately. Avoid overriding host and port in `redis_options`.
- With `client`, pass neither `redis_options` nor Sentinel settings, and leave `cluster=False` even for a borrowed `redis.asyncio.RedisCluster`. Use `redis.asyncio.Redis` for standalone. Replica reads are unsupported. Borrowed pools retain their own timeouts and limits.

## Lifecycle and routing

- `await app.start() → Self` checks connectivity, initializes configuration and ensures the `workers` consumer group on each partition. Repeated calls reuse the active client. Database operations can start it lazily.
- `await app.aclose() → None` releases owned connections. `async with app` calls start on entry and closes on exit. Stop consumer and scheduler loops first. Never share active connections across process boundaries.
- `app.route` exposes `namespace`, `queue` and `partitions`. Its helpers `prefix(partition)` (key prefix), `new_id(key=None)` (fresh ID) and `parse(job_id)` (partition) describe internal routing. Generating an ID does not enqueue a job. Use [Task & enqueue](https://github.com/cdkcyxws/runrill/wiki/Tasks) and [Job & progress](https://github.com/cdkcyxws/runrill/wiki/Jobs) for queue operations.

[Source · Runrill](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_app.py) · [Redis](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_connection.py) · [Production deployment](https://github.com/cdkcyxws/runrill/wiki/Deployment)
