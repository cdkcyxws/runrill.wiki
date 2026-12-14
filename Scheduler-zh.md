[English](https://github.com/cdkcyxws/runrill/wiki/Scheduler) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh)

# Scheduler

Runrill `0.1.0rc2` · Python API

Scheduler 按固定间隔或 UTC cron 周期投递任务，由 [Worker](https://github.com/cdkcyxws/runrill/wiki/Worker-zh) 执行。一次性延迟投递可使用 `EnqueueOptions.delay` 或 `EnqueueOptions.run_at`，只需运行 Worker，无需额外启动周期调度器。

## 创建调度器

`Scheduler(app, *, poll_interval=0.25)`

| 参数 | 默认值 | 范围和作用 |
| --- | --- | --- |
| `app` | 必填 | `Runrill` 实例。添加调度前先在此应用注册处理函数。同队列的 Worker 也要注册对应任务。 |
| `poll_interval` | `0.25` | 仅按关键字传入。检查完一轮调度定义后的等待秒数，大于 0 且不超过 315,360,000。数值无效时抛出 `ValueError`。 |

构造方法创建带有 `app` 和 `poll_interval` 属性的实例。启动调度器时才访问 Redis。时间参数接受内置 `int` 或 `float`，拒绝布尔值、无穷值和 NaN。

## 注册调度

`Scheduler.add(schedule_id, name, args=(), kwargs=None, *, interval=None, cron=None, overlap="skip") -> None`

该同步方法在本地校验并保存任务请求的快照，返回 `None`。两种定时方式必须且只能选择一种。最后三个参数仅按关键字传入。

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `schedule_id` | 必填 | 稳定的字符串 ID，限 1 至 64 个 ASCII 字母、数字、下划线或短横线。在本调度器内唯一。同一队列的多实例使用相同 ID 时，会定位到同一分区和调度记录。 |
| `name` | 必填 | 已注册任务的字符串名称。注册名与调度 ID 的字符和长度限制相同。 |
| `args` | `()` | 任务的位置参数序列。省略自动注入的 `TaskContext`。 |
| `kwargs` | `None` | 任务的关键字参数映射，键为字符串。`None` 表示无关键字参数。 |
| `interval` | `None` | 秒数，大于 0 且不超过 315,360,000。取整到毫秒，最小为 1 毫秒。首次触发时间为 Redis 初始化调度记录后再经过一个间隔。 |
| `cron` | `None` | 最长 64 个字符的 UTC 五字段表达式。首次触发时间为下一个匹配的整分钟。 |
| `overlap` | `"skip"` | `"skip"` 在上次任务仍排队、运行或等待重试时跳过本次并推进时间。`"allow"` 允许在上次任务仍活跃时投递新任务。 |

编码后的请求包含任务名和两组参数，整个请求的 UTF-8 JSON 不得超过 256 KiB。数值必须有限，对象键必须是字符串。请求最外层的深度为零，超过 32 层的值会被拒绝。详见[任务注册](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh)。

### cron 支持的语法

按下表顺序填写五个用空白字符分隔的字段。每个字段接受 `*`、单个整数或 `*/n`。步长从该字段的最小值开始计算。整数和步长使用一至两位 ASCII 数字，允许前导零。

| 字段 | 整数范围 | 步长范围 |
| --- | --- | --- |
| 分钟 | 0–59 | 1–60 |
| 小时 | 0–23 | 1–24 |
| 日 | 1–31 | 1–31 |
| 月 | 1–12 | 1–12 |
| 星期 | 0–6，周日为 0 | 1–7 |

日和星期至少有一项必须为字面量 `*`。在这项检查中，`*/1` 仍算作限定条件。解析器会拒绝不存在的月日组合。匹配日期时会考虑闰年，跳过没有指定日期的月份。

所有时间均为 UTC，不应用本地夏令时调整。不支持秒字段、时区字段、英文月份或星期名、列表、范围及宏。

## 启动与停止

| 方法 | 行为和返回值 |
| --- | --- |
| `async Scheduler.run() -> None` | 启动应用，按注册顺序逐项检查，等待 `poll_interval` 后重复。没有调度定义时会等待后续注册或停止请求。正常停止时返回 `None`。 |
| `Scheduler.stop() -> None` | 同步设置停止标记并唤醒等待中的循环，返回 `None`。当前 Redis 操作仍可能完成。可以重复调用。重启时使用新的调度器实例。 |

等调度循环退出后再关闭应用。停止调度器会保留已投递的任务和 Redis 中的调度位置。也可通过 [CLI](https://github.com/cdkcyxws/runrill/wiki/CLI-zh) 在独立进程中加载相同定义。

### 触发时间、多实例与重启

是否到期由 Redis 服务器时间判定。调度记录在所属分区中保存配置摘要、下次到期时间和最近投递的任务 ID。首次初始化只记录下一个触发时刻。已存在的调度从保存的位置继续。一次检查发现错过多个时刻时，会合并成一次投递，仍受重叠策略约束。固定间隔保留原有节奏。轮询和 Worker 的空闲情况可能推迟实际执行。

多个调度器竞争时，会在同一次 Redis 操作中校验保存的位置、投递任务并推进时间。使用过期位置的实例会在后续轮次重新读取。分区积压达到 `max_pending` 时，调度器记录警告，保留到期时间供下轮重试。任务执行仍遵循[至少一次投递语义](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh)。

**所有实例都应使用相同定义。** 配置摘要包含任务请求、时间和重叠策略。修改定义时，先让全部实例停用旧定义，再注册新 ID。从进程中移除定义后，Redis 仍会保留原记录。只有注册了该定义且正在运行的调度器才能继续投递。

## 错误处理

| 阶段 | 行为 |
| --- | --- |
| 注册 | ID 无效或重复、重叠策略错误、定时方式选择错误、cron 表达式无效时抛出 `ConfigurationError`。时间参数无效时抛出 `ValueError`。参数与处理函数签名不符时抛出 `TypeError`。任务未注册或 JSON 请求无效时抛出 `InvalidPayload`。 |
| 启动或轮询 | 应用配置和启动错误向调用方传播。已存定义冲突、调度位置无效或记录跨分区时，`run()` 可能抛出 `ConfigurationError`。只有访问 Redis 时才能发现已存定义冲突。 |
| 启动后短暂断连 | 遇到 Redis 连接错误和超时、`ClusterDownError`、`RedisClusterException`、`TryAgainError` 或 `OSError` 时，`runrill.scheduler` 记录警告，调度器在后续轮次重新读取调度位置。其他命令错误可能导致循环退出。 |

配置和排查步骤见[应用配置](https://github.com/cdkcyxws/runrill/wiki/Configuration-zh)和[故障排查](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)。
