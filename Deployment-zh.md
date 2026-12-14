[English](https://github.com/cdkcyxws/runrill/wiki/Deployment) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh)

# 部署 Runrill

Runrill `0.1.0rc2` 是发行候选。上线前，请在隔离的 Redis 环境中演练部署、故障切换和恢复。测试环境的拓扑、权限和网络路径应尽量与生产环境一致。

## 选择 Redis 拓扑

Runrill 从主节点读取任务的权威状态。选择拓扑时，先确定主节点故障后如何恢复，以及负载是否需要分片。

| 拓扑 | 连接方式 | 上线前验证 |
| --- | --- | --- |
| 单机（Standalone） | URL 指向可写的 Redis 主节点。 | 演练持久化和数据恢复。主节点地址变化时，由部署方将客户端切换到新地址。 |
| Sentinel | 通过 `sentinels` 和 `service_name` 发现当前主节点。数据节点的数据库、认证和 TLS 配置仍取自 URL。 | 从应用所在的各个网络验证能否发现并连接升为主节点的副本。通过 `sentinel_options` 单独配置发现节点的凭据和 TLS。 |
| Cluster | 通过 `cluster` 启用集群模式，从种子节点发现槽位路由。仅支持数据库 0。 | 应用必须能访问拓扑公布的所有节点地址。验证槽迁移期间的重定向，以及故障切换后能否访问新主节点。 |

上述拓扑的兼容性测试覆盖 CPython 3.11–3.15、redis-py 8.1.0 和 8.2.0、Redis 7.2.17 和 8.12.2，另实测了 Redis 7.4.12。各组合覆盖的场景不同。请验证实际部署所用的版本和 Redis 功能。

## 安排进程与启动顺序

1. **先启动注册了全部任务的 Worker。** 每个进程单独创建应用、事件循环和连接。各 Worker 的处理函数签名、超时和重试策略应保持一致。Worker 收到未注册的任务时，任务可能直接失败。
2. **开放流量前跑通一个任务。** 投递一个影响范围有限的任务，从另一进程读取结果并检查执行历史。如果找不到任务，同时核对 Redis 地址和队列标识。
3. **按需启用周期调度。** 延迟任务和重试任务由 Worker 在到期后转入队列。独立的[调度器](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh)负责创建周期任务。多个调度器实例须使用相同定义。仅启动调度器无法执行任务。

将 CPU 密集处理移出事件循环，给心跳协程留出执行机会。并发上限按 Worker 进程计算。两个进程各有 8 个并发名额时，最多可同时运行 16 个处理函数。提高并发前先核对下游服务的连接上限。

## 规划队列容量和连接数

| 配置 | 默认值 | 运维影响 |
| --- | --- | --- |
| `partitions` | 4 | 每个队列固定为 1–256 个分区。每个分区的键位于同一 Redis 哈希槽。多个分区可能落到同一主节点。 |
| `max_pending` | 每分区 100,000 | 统计就绪流中的记录（含运行中的任务）以及等待到期的延迟和重试任务。目标分区已满时，新投递会抛出 `QueueFull`，即使其他分区还有余量。 |
| `retention` | 86,400 秒 | 从任务进入终态时开始计时。活跃任务不会因保留期到期而消失。保留时长要覆盖排查和对账所需的时间。 |
| `max_connections` | 每个连接池 64 | Cluster 按节点计算。估算时要考虑全部进程、并发 Redis 命令、状态查询和心跳峰值。 |
| `socket_connect_timeout` 和 `socket_timeout` | 分别为 3 秒和 5 秒 | 分别限制连接和命令等待时间。正常运行和故障切换时都要测量延迟。 |

使用专用 Redis 并启用 `noeviction`。按活跃任务、保留中的终态任务、索引、历史和进度估算内存峰值，为复制和 AOF 重写留出空间。JSON 请求整体和结果各自最多可达 256 KiB。仅限制积压数量无法避免内存耗尽。

所有参与进程应使用相同的 `namespace`、`queue`、`partitions`、`retention` 和 `max_pending`。改变命名空间或队列名会选中另一组数据。同一队列出现配置冲突时，启动会抛出 `ConfigurationError`。连接选项详见[配置](https://github.com/cdkcyxws/runrill/wiki/Configuration-zh)。

## 保护部署环境

- 只允许可信进程访问 Redis。按队列键前缀限制每个 ACL 用户的权限。使用实际部署凭据验证启动、执行、重试、进度、清理和恢复。即使进程只查询任务，启动时也可能需要创建消费组。Sentinel 和 Cluster 的节点发现还需要额外权限。
- 通过密钥管理服务或受保护的环境变量提供凭据。使用 URL 和 `redis_options` 配置数据节点的 TLS，保留证书和主机名校验。在发现连接和数据连接上分别验证证书轮换。
- 限制应用模块、`--app-dir` 指定目录和停机文件的修改权限。导入模块会执行本机 Python 代码。模块初始化仅做配置和任务注册。
- 在应用层控制任务查询与死信重投权限。Redis 以明文 JSON 存储参数、结果和进度。避免在任务数据、日志和命令行参数中放入凭据或个人信息。

## 监控、停机和迁移

**按分区**监控积压数量和超过到期时间仍未执行的任务。先将消费组的待确认记录与活跃租约对照，再判断是否卡住。同时关注死信、续租错误、Redis 内存、复制延迟和持久化失败。可通过[故障排查](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)定位问题，并参考[可靠性与恢复](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh)判断何时可以安全重投。

计划停机时，先暂停投递和周期调度，保留 Worker 运行，直到需要处理的积压已排空。随后通过信号请求停机，或在受控目录创建 `--stop-file` 指定的文件。重启前移走该文件。Worker 默认等待在途任务 10 秒，然后请求取消。进程管理器还应为连接清理预留时间。嵌入式服务应等 Worker 和调度器退出后再调用 `Runrill.aclose`。借用的客户端仍由调用方负责关闭。

需要改变分区数或迁移不兼容的数据格式时，先停写并排空延迟、等待重试和运行中的任务。保存对账信息，切换到新命名空间，验证任务全流程后再恢复流量。保留旧命名空间的访问能力，供仍需查询的任务使用。请勿删除配置键强行迁移。

[Worker 生命周期](https://github.com/cdkcyxws/runrill/wiki/Worker-zh) · [命令行](https://github.com/cdkcyxws/runrill/wiki/CLI-zh) · [Wiki 首页](https://github.com/cdkcyxws/runrill/wiki/Home-zh)
