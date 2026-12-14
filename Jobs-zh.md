[English](https://github.com/cdkcyxws/runrill/wiki/Jobs) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh)

# 查询任务与订阅进度

`Task.enqueue` 和 `Runrill.enqueue` 返回不可变的 `Job[R]` 句柄，字段为 `app` 和 `id`。保存编号及队列配置。其他进程可同步调用 `app.get_job(job_id: str) → Job[Any]`，它会检查编号格式、队列名和分区范围。直接构造 `Job(app, id)` 会跳过这一步。实际存在性要在访问 Redis 时才能确认。

编号由队列名、从零开始的十进制分区号和 32 位小写十六进制字符串组成，点号分隔。命名空间不在编号内。不要将任务编号用作授权凭据。

## Job 方法

|调用|返回与行为|
|---|---|
|`await job.status()`|返回字符串枚举 `Status`，见下表。|
|`await job.result(timeout=None)`|成功时返回解码结果 `R`。默认无限等待，指定秒数到期后在本地抛出内置 `TimeoutError`。失败抛出 `JobFailed`，取消抛出 `JobCancelled`。|
|`await job.cancel()`|接受非终态任务的取消请求返回 `True`，包含运行中重复请求。等待中的任务立即取消，运行中写入持久取消请求。终态返回 `False`。|
|`await job.history()`|返回 `list[dict]`，最近 100 次已结束尝试，按先后顺序排列。字段为 `attempt`、`fence`、`started`、`finished`（Redis Unix 毫秒时间戳）和 `reason`。执行前取消不会生成尝试记录。|
|`await job.parent_id()`|重投任务返回父编号，普通任务返回 `None`。|
|`await job.progress()`|最新 `Progress` 快照或 `None`。新尝试领取时清除快照，修订号跨尝试递增。|
|`job.watch(after=0)`|`Progress` 异步迭代器，直接使用 `async for`。游标须为非负整数，依序返回大于游标的修订，到达终态时结束。|

访问不存在或已过期的任务抛出 `JobNotFound`。等待超时不会取消任务。`result` 和 `watch` 遇到部分暂时性 Redis 错误时会等待 0.25 秒后重试。需要限制订阅时长时可在外部设置期限，见 [基础教程](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh)。

## Status

|成员|值|含义|
|---|---|---|
|`SCHEDULED`|`scheduled`|等待首次到期。|
|`QUEUED`|`queued`|等待 Worker 领取。|
|`RUNNING`|`running`|已领取，可能存在尚未处理的取消请求。|
|`RETRY_WAIT`|`retry_wait`|重试退避中。|
|`SUCCEEDED`|`succeeded`|终态，已提交结果。|
|`FAILED`|`failed`|终态，已保存失败原因码。|
|`CANCELLED`|`cancelled`|终态，取消已生效。|

## TaskContext 与 Progress

`TaskContext` 是 Worker 注入的不可变对象。包含 `job_id: str`、`attempt: int`（从 1 开始）、`fence: int`（每次领取递增）和内部持有凭据 `token: str`。不要暴露 token。只读属性 `cancelled: bool` 表示本地心跳检测到的取消信号，可能晚于 Redis 中的请求。清理资源后应让取消继续传播。

`await ctx.update_progress(percent: float, message: str = "", *, stage: str = "") → int`

- 返回新修订号。进度接受 0–100 的整数或浮点数，包含两端，不接受布尔值。消息最多 256 字符，阶段最多 64 字符。非法字段抛出 `ValueError`。已请求取消或失去执行权时可能抛出 `LeaseLost`。
- 不可变对象 `Progress(revision: int, attempt: int, percent: float, message: str, stage: str)` 的五个字段均必填。按修订号排序，百分比可以重复或下降。完成和重试不会自动上报百分比。
- 订阅约每 0.1 秒轮询一次，只保留最近 100 个事件。若下个修订已缺失，游标推进到最新修订，有快照时返回当前快照。订阅结束不代表成功，需再读取结果。

## 死信

`await app.dead_letters(partition=0, *, offset=0, limit=50) → list[Job[Any]]` 查询单个分区内未过期的失败任务，按过期分值降序排列。分区号须有效，偏移量非负，每页 1–100 项。记录到期会影响翻页。

`await app.redrive(job_id, *, idempotency_key) → Job[Any]` 要求父任务已失败、提供新的非空幂等键且本地已注册任务。新投递保留父编号与原输入。父任务仍为失败。失败父任务和重投键都还在保留期内时，重复同一修复请求返回同一子任务。Runrill 先读取父任务。父记录过期后，即使重投键仍存在，重投也会抛出 `JobNotFound`。

[进阶教程](https://github.com/cdkcyxws/runrill/wiki/Advanced-zh) · [异常与原因码](https://github.com/cdkcyxws/runrill/wiki/Errors-zh) · [Source](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_app.py)
