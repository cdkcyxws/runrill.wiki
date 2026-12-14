[English](https://github.com/cdkcyxws/runrill/wiki/Configuration) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Configuration-zh)

# Runrill · 队列与连接参数

一个 `Runrill` 实例表示一个逻辑队列。公共名称从 `runrill` 导入。构造器只有 `url` 可按位置传递，其余参数仅限关键字。时间未特别标注时单位为秒。

## 构造参数

|参数|默认值|含义及校验|
|---|---|---|
|`url: str`|`redis://localhost:6379/0`|由 redis-py 解析的数据连接地址。普通连接用 `redis://`，TLS 用 `rediss://`。借用客户端时忽略。|
|`namespace: str`|`"default"`|隔离前缀，不同环境使用不同值。|
|`queue: str`|`"default"`|队列名称，写入任务编号。|
|`partitions: int`|`4`|1–256，决定路由和就绪流数量。|
|`retention: float`|`86400`|终态后任务、历史、进度事件和关联幂等记录的保留时间。正数，最多 315360000，换算为毫秒后用 Python `round` 取整（正好居中时取偶数），最低 1 毫秒。|
|`max_pending: int`|`100000`|1–1,000,000,000，**每个分区**单独计数。准入时统计就绪流条目（含仍在流中的运行任务）与延迟、待重试条目之和。|
|`cluster: bool`|`False`|创建异步 RedisCluster，仅支持 DB 0。|
|`sentinels`|`None`|非空 (主机, 端口) 序列，必须提供服务名，与集群模式互斥。|
|`service_name: str`|`None`|Sentinel 监控的主节点服务名，仅在传入 Sentinel 节点时有效。|
|`client`|`None`|借用异步 Redis 或 RedisCluster 主节点客户端，由调用方配置并关闭。|
|`redis_options`|`None`|数据客户端参数映射，URL 中解析出的值优先。|
|`sentinel_options`|`None`|独立的发现连接参数映射，必须同时提供 Sentinel 节点。|

命名空间、队列名、任务名和调度 ID 均须符合 `[A-Za-z0-9_-]{1,64}`。首次启动时 Redis 写入配置标记。同一命名空间和队列的所有客户端必须使用一致的数据版本、分区数、毫秒保留期和积压上限。即使队列已空，直接改变这些值也可能触发 `ConfigurationError`。请使用新命名空间并排空旧队列。

## 连接默认值

以下默认值分别应用于 Runrill 创建的数据客户端和 Sentinel 客户端。其他选项透传给 redis-py，驱动可能拒绝不支持的组合。不要在示例或日志中放入凭据。

|选项|默认值|约束|
|---|---|---|
|`socket_connect_timeout` / `socket_timeout`|`3` / `5`|分别限制建连和套接字操作，均须为有限正数。|
|`max_connections`|`64`|连接池参数，与 Worker 并发数分开配置。|
|`retry`|`Retry(NoBackoff(), 0)`|默认重试策略。Cluster 仍可能处理重定向。|
|`protocol`|`2`|借用客户端也必须满足。|
|`decode_responses` / `legacy_responses` / `encoding`|`False` / `True` / `"utf-8"`|必须满足的有效值，保持字节响应。|

- 不允许传入 `connection_class`、`connection_pool`、`read_from_replicas`、`load_balancing_strategy`，即使设为假值也不行。TLS URL 单独处理。
- 使用 Sentinel 时，主节点地址由服务发现决定，URL 主机与端口被移除。单独配置发现连接的认证与 TLS，不要在 `redis_options` 中指定主机或端口。
- 指定 `client` 时省略 `redis_options` 及 Sentinel 相关配置。即使借用 `redis.asyncio.RedisCluster` 也保持 `cluster=False`。单机使用 `redis.asyncio.Redis`。不支持副本读。借用的池保留自己的超时与连接数设置。

## 生命周期与路由

- `await app.start() → Self` 检查连接、初始化配置并确保每个分区有 `workers` 消费组。重复调用复用当前客户端。访问数据库时也可延迟启动。
- `await app.aclose() → None` 回收自建连接。`async with app` 进入时启动，退出时关闭。应先停止消费者和调度循环。不要跨进程复用已连接的客户端。
- `app.route` 提供 `namespace`、`queue` 和 `partitions`。其辅助方法 `prefix(partition)` 返回键前缀、`new_id(key=None)` 生成新编号、`parse(job_id)` 返回分区号，反映内部路由。生成编号并不会投递任务。操作队列请看 [注册与投递](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh) 和 [任务状态与进度](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh)。

[Source · Runrill](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_app.py) · [Redis](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_connection.py) · [生产部署](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh)
