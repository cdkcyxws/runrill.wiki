[English](https://github.com/cdkcyxws/runrill/wiki/Worker) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Worker-zh)

# Worker

Runrill `0.1.0rc2` · Python API

Worker 在一个应用队列中执行已注册的异步任务，还负责将到期的延迟任务和重试任务放回就绪队列、为运行中的任务续租、回收未完成的工作。一次性延迟任务只需运行 Worker。需要周期投递时，还要运行 [Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh)。

## 构造参数

`Worker(app, *, concurrency=8, poll_interval=0.05, shutdown_timeout=10, lease=30)`

构造时创建 Worker 实例，此时尚未连接 Redis。`app` 之后的选项只能按关键字传入。数值无效时抛出 `ValueError`。时间参数以秒计，接受内置 `int` 或 `float`，拒绝布尔值、无穷值和 NaN。

| 参数 | 默认值 | 范围和作用 |
| --- | --- | --- |
| `app` | 必填 | 已注册该队列处理函数的 `Runrill` 实例。[队列配置](https://github.com/cdkcyxws/runrill/wiki/Configuration-zh)须与生产者一致。 |
| `concurrency` | `8` | 1 至 1,024 的内置 `int`。本 Worker 所有分区共享的并发执行上限。每个 Worker 进程独立计数。 |
| `poll_interval` | `0.05` | 大于 0 且不超过 315,360,000。轮询各分区后无可用任务时的等待时间。等待越久，领取和回收可能越迟。 |
| `shutdown_timeout` | `10` | 大于 0 且不超过 315,360,000。消费循环退出后，所有在途任务共享的宽限时间。 |
| `lease` | `30` | 0.1 至 315,360,000。Redis 中的执行租期，取整到毫秒。正常续租可让任务持续运行超过初始租期。 |

实例公开 `app`、`concurrency`、`poll_interval` 和 `shutdown_timeout` 属性。处理函数的执行时限由[任务注册](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh)时的 `timeout` 控制。[Job.result](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh) 的超时时间控制调用方等待多久。

## 启动与停止

| 方法 | 行为和返回值 |
| --- | --- |
| `async Worker.run() -> None` | 按需启动应用，随后进入消费循环。正常停止后返回 `None`。生产者投递期间应保持消费协程运行。 |
| `Worker.stop() -> None` | 同步请求停止，唤醒空闲 Worker，返回 `None`。可以重复调用。停止标记会保留，重启时应创建新 Worker。 |

先请求停止，再等待 `run()` 返回，所有使用方停止后再关闭应用。应用生命周期由调用方管理。停止请求会保留排队中的任务，其他 Worker 仍可领取。

宽限期结束后，Worker 请求取消未完成的协程，并放弃这些任务尚未提交的结果。未确认的任务可由后续 Worker 回收。Worker 会等待协程清理，并尽力移除没有待确认消息的消费者记录。处理函数若吞掉 `asyncio.CancelledError` 或阻塞事件循环，停机可能超过宽限期。需要强制退出时限时，请使用进程管理器。[CLI](https://github.com/cdkcyxws/runrill/wiki/CLI-zh) 已为其子进程提供此机制。

## 投递与恢复

有空闲并发名额时，Worker 轮流检查各分区，优先处理已回收的待确认消息。延迟任务到期和租约过期均以 Redis 服务器时间为准。并发名额用满时，本 Worker 会等到有可用名额后再扫描。设置时限时应考虑排队、网络和轮询延迟。

| 事件 | 处理方式 |
| --- | --- |
| Worker 领取排队任务 | 尝试次数和 `fence` 递增，并为本次执行生成新令牌。写入进度或提交结果前会校验执行归属、消息代次和租约有效期。 |
| 长任务持续让出事件循环 | 心跳间隔通常为租期的三分之一，最长 0.5 秒。续租通信失败后会重试。若 Redis 明确拒绝当前执行权，Worker 会请求取消处理协程。 |
| 运行中的任务收到取消请求 | 下一次观察到请求的心跳会设置 `TaskContext.cancelled`。Worker 会先等待 0.1 秒与四分之一租期中的较短者，再请求取消协程。任务完成或回收时，持久化的取消请求优先。 |
| 进程读取消息后退出 | 其他 Worker 可回收待确认消息。仅改变 Stream 消费者归属不会导致有效的执行租约失效。 |
| 执行租约过期 | 每个任务最多因租约过期重新排队三次。第四次过期时，若没有优先处理的取消请求或索引错误，任务以 `lease_expired` 失败。回收次数与处理函数重试次数分别计算。 |

## 错误与日志

启动时可能抛出 `ConfigurationError`、Redis 连接错误或命令错误。消费过程中遇到 Redis 或操作系统错误，Worker 会记录警告，等待 `poll_interval` 与 0.1 秒中的较长者再检查。取消 `run()` 协程会触发清理，并可能向调用方传播 `asyncio.CancelledError`。

| 任务结果 | 处理方式 |
| --- | --- |
| `handler_error` 或 `timeout` | 处理函数的普通异常和执行超时可按任务配置重试。退避间隔逐次翻倍，最长 86,400 秒。处理函数在执行时限到达前自行抛出的 `TimeoutError` 计为 `handler_error`。 |
| `invalid_payload`、`invalid_index` 或 `handler_cancelled` | 请求或结果无效、幂等索引损坏、处理协程自行取消时，均不触发处理函数重试。持久化的任务取消请求优先于处理函数结果。 |
| 最终失败 | 任务进入所属分区的死信索引。获取结果时抛出带原因码的 `JobFailed`。已取消任务抛出 `JobCancelled`。 |

`runrill.worker` 记录器在 INFO 级别输出任务 ID 和尝试次数。每个 Worker 的连接、续租及提交被拒警告共享五秒一次的频率限制。队列名、参数、结果、进度和应用日志中都应避免包含凭据。

在 Redis 数据集保留的前提下，任务按至少一次语义投递。旧处理协程可能已产生外部副作用，随后提交结果才被拒绝。请在业务侧实现幂等，详见[可靠性](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh)和[故障排查](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)。
