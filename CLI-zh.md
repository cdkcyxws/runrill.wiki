[English](https://github.com/cdkcyxws/runrill/wiki/CLI) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/CLI-zh)

# 命令行接口

Runrill `0.1.0rc2` · CLI 参考

安装后的 `runrill` 命令行入口和 Python 的 `runrill` 模块提供相同的五个子命令。先选一个子命令，再提供目标、位置参数和选项。顶层和各子命令均可用 `-h` 或 `--help` 查看文本帮助。完整操作步骤见[教程](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh)。

## 子命令与目标对象

| 子命令 | 必填位置参数，按顺序排列 | 用途 |
| --- | --- | --- |
| `worker` | `module:app` | 启动一个或多个 [Worker](https://github.com/cdkcyxws/runrill/wiki/Worker-zh) 进程，消费应用队列中的任务。 |
| `scheduler` | `module:scheduler` | 启动一个 [Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh) 进程，按注册的调度定义投递任务。任务由 Worker 执行。 |
| `status` | `module:app`、`job_id` | 查询一次当前状态，无需等待任务结束。 |
| `dead` | `module:app` | 分页查询指定分区中仍在保留期内的失败任务 ID。 |
| `redrive` | `module:app`、`job_id` | 为保留期内的失败任务重新投递一个关联任务。下表中的两个重投选项均为必填。 |

目标由可导入的 Python 模块名和单个属性名组成，二者用冒号分隔。模块名可包含点号，各段及属性名均须为 Python 标识符。`app` 和 `scheduler` 是属性名占位符。属性应指向已有的 `Runrill` 实例，`scheduler` 子命令则要求 `Scheduler` 实例。CLI 不会调用工厂函数。

所有子命令都接受 **`--app-dir`**。省略时使用正常的 Python 模块搜索路径。传入时必须是已存在目录的绝对路径，CLI 会将该目录放到模块搜索路径最前面。子命令的长选项请使用全名。Redis 设置、队列配置和注册的任务来自加载的对象。

**只加载可信模块和目录。** 查询操作也会执行模块顶层代码，顶层应仅配置应用和注册任务。不要让外部请求决定模块、导入目录或停止文件。凭据应通过受保护的配置提供，避免放入可能在进程列表或终端历史中显示的参数。

## 服务选项

| 选项 | 适用命令 | 默认值 | 范围和行为 |
| --- | --- | --- | --- |
| `--processes` | `worker` | `1` | 整数 1–64，管理进程启动的子进程数。 |
| `--concurrency` | `worker` | `8` | 整数 1–1,024，每个子进程的所有分区共享此并发上限。整组配置的并发容量为进程数乘以单进程并发数。 |
| `--lease` | `worker` | `30` | 0.1 至 315,360,000 秒。处理函数运行期间由 Worker 续租。 |
| `--shutdown-timeout` | `worker`、`scheduler` | `10` | 大于 0 且不超过 86,400 秒。设置管理进程的停机宽限期，也控制 Worker 等待在途任务的时间。 |
| `--stop-file` | `worker`、`scheduler` | 未设置 | 文件系统路径。管理进程检查该路径是否存在。相对路径以管理进程的工作目录为准。 |

即使只启动一个子进程，CLI 也使用 `spawn`。每个子进程自行导入目标并建立应用连接。Worker 使用 Python API 默认的 0.05 秒轮询间隔。Scheduler 使用已注册对象的轮询间隔。两种服务均未提供设置轮询间隔的 CLI 选项。

### 停机

在平台支持相应信号的情况下，向管理进程发送 `SIGINT`、`SIGTERM` 或 `SIGBREAK`，也可在受控目录创建停止文件。若停止文件在启动前就已存在，可能不会创建任何子进程，退出码仍为 `0`。CLI 会保留该文件，重启前请移走。

收到停止请求或任一子进程退出时，管理进程会通知整组停止。Worker 停止领取新任务，等待在途任务完成。Scheduler 停止投递新的周期任务。各子进程共享 `--shutdown-timeout` 加两秒清理时间的截止时限。到期后，管理进程会强制结束仍在运行的子进程，整组最多再等一秒。强制结束计为失败。未确认的任务可能在恢复后再次执行。

## 状态、死信与重投

请传入生产者返回的完整 `job_id`。它包含队列名、分区号和 32 位小写十六进制后缀。目标应用须使用原来的命名空间和队列。ID 格式错误或分区不属于此队列时，可能在查询前就失败。ID 格式正确但没有保留记录时，返回 `job_not_found`。

| 选项 | 命令 | 默认值 | 范围和行为 |
| --- | --- | --- | --- |
| `--partition` | `dead` | `0` | 小于应用分区数的非负整数。应用在运行时检查上限。 |
| `--offset` | `dead` | `0` | 非负整数。在所选分区跳过指定数量的 ID。 |
| `--limit` | `dead` | `50` | 整数 1–100，单次最多返回的 ID 数量。 |
| `--idempotency-key` | `redrive` | 必填 | 长度为 1–256 个 UTF-8 字节的新键。重试完全相同的重投请求时复用该键。 |
| `--confirm` | `redrive` | 必填 | 表示操作者确认重投。另需通过操作系统权限和 Redis ACL 限制访问。 |

死信列表排除已过期条目，每次调用最多清除 128 个已过期索引，按到期时间从晚到早返回仍在保留期内的 ID。各分区需分别查询。新任务失败或记录过期时，分页结果可能变化。查询也会启动应用，可能初始化队列配置和消费组。分配权限时要考虑这些写入。

重投前先核实原任务的外部副作用并修复失败原因。CLI 会对照当前任务注册表校验原始请求，重新投递时不保留原来的延迟。原任务继续保持失败状态。新任务可能落在另一个分区，并将原 ID 记为父任务 ID。原失败任务和重投键都在保留期内时，同一请求复用同一键会返回同一个新任务。其他请求复用该键会导致幂等冲突。

## 输出和退出码

除文本帮助外，CLI 向标准输出逐行写入 JSON 对象。请将应用自身的日志与该输出流分开。

| 命令 | 输出字段 |
| --- | --- |
| `worker`、`scheduler` | 每个正常运行的子进程报告 `event`（`started` 或 `stopped`）、`role`（`worker` 或 `scheduler`）和数字 `pid`。异常退出时可能缺少停止事件。 |
| `status` | `job_id` 和 `status`。状态可能为 `scheduled`、`queued`、`running`、`retry_wait`、`succeeded`、`failed` 或 `cancelled`。响应省略任务参数和结果。 |
| `dead` | `jobs`，可能为空的任务 ID 数组。 |
| `redrive` | 新建或复用任务的 `job_id`，以及原失败任务的 `parent_id`。 |

CLI 将已处理的错误以含 `error` 字段的 JSON 对象写入标准错误。应用代码和其他库的日志也可能出现在该输出流。

| 退出码 | 错误码 | 含义 |
| --- | --- | --- |
| `0` | 无 | 查询、投递成功，服务正常停止，或已显示帮助。查到失败任务的状态也属于查询成功。 |
| `1` | `job_not_found` | 任务不存在或已过期。 |
| `1` | `idempotency_conflict` | 该键已经关联了其他请求。 |
| `1` | `service_failed` | 服务子进程失败或被管理进程强制结束。检查模块加载、Redis 访问和处理协程的停机行为。 |
| `1` | `command_failed` | 其他运行错误，包括查询时导入失败、任务 ID 无效、分区越界、任务不符合重投条件或队列已满。 |
| `2` | `invalid_arguments` | 语法或选项校验失败。错误对象还包含 `help` 字段。 |

访问控制和恢复说明见[部署](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh)、[任务查询](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh)和[故障排查](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)。
