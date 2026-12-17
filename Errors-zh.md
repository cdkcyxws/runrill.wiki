[English](https://github.com/cdkcyxws/runrill/wiki/Errors) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Errors-zh)

# 异常与失败原因码

先定位错误发生的位置。投递被拒绝、一次执行失败和本地等待中断的后果不同。再次投递前先确认任务状态。

## 公共异常

以下八种具体异常都继承自 `RunrillError`，其基类为 `Exception`。`ConfigurationError` 和 `InvalidPayload` 还继承 `ValueError`，先捕获具体类型。

|异常|触发位置|处置|
|---|---|---|
|`ConfigurationError`|路由非法、共享配置不一致、任务版本不兼容、连接配置错误、重复注册或调度冲突。|核对生效参数与各进程部署的定义。|
|`InvalidPayload`|未注册任务、请求结构错误、非法 JSON 值、超过大小或深度限制。|检查注册、参数及序列化。|
|`IdempotencyConflict`|保留中的键对应不同请求指纹。|核对原参数、投递时机及重投父编号。|
|`QueueFull`|目标分区积压达到准入上限。|限制投递速率，检查消费者，重试时沿用原键。|
|`JobNotFound`|读取或取消时，格式合法的编号没有对应任务。|核对命名空间、数据库、保留期及数据丢失风险。|
|`JobCancelled`|`result()` 发现任务已取消。|停止等待并核对外部副作用。|
|`JobFailed`|`result()` 发现任务最终失败。|用 `str(exc)` 读取脱敏原因码并查询历史。|
|`LeaseLost`|已请求取消或失去执行权后，进度写入被拒绝。|停止旧尝试的后续写操作。|

## Worker 记录的原因

|原因码|含义|
|---|---|
|`handler_error`|处理函数或调用出错。Worker 期限未到时，业务主动抛出的 `TimeoutError` 也属此类。|
|`timeout`|Worker 的执行期限已到。|
|`handler_cancelled`|处理协程被取消，未按任务取消请求提交终态。|
|`invalid_payload`|任务体无效、缺少注册、消息数据不兼容、处理函数抛出 `InvalidPayload` 或返回值无法编码。|
|`invalid_index`|领取或恢复时幂等索引缺失或不一致。|
|`lease_expired`|租约过期后回收了本次尝试，或已耗尽恢复次数。|

只有 `handler_error` 和 `timeout` 使用常规重试额度。历史也可记录 `succeeded` 或 `cancelled`。格式错误的流条目可能作为 `bad_message` 隔离，不产生常规执行尝试。原始处理异常不会返回给调用者。

## 其他错误

- 同步处理函数、上下文位置错误或签名绑定失败可抛出 `TypeError`。编号、时长、重试次数、进度、游标、分页无效或重投非失败任务可抛出 `ValueError`。
- 等待产生的内置 `TimeoutError` 只影响本次等待。redis-py 的连接、认证、超时及响应错误可能直接传出，不属于 `RunrillError`。未收到响应不能证明写入失败。
- `0.1.0rc2` 的 `job.result()` 可能持续重试被拒绝的凭据，最终抛出 `TimeoutError`。可用一次 `job.status()` 查询区分认证失败和任务尚未完成。`0.1.0` 的 `result()` 和 `watch()` 会传出认证和 ACL 权限错误，短暂断线仍会重试。Cluster 发现失败时，访问错误可能封装在 `RedisClusterException` 的异常链中。

[命令行参考](https://github.com/cdkcyxws/runrill/wiki/CLI-zh) · [常见问题与排障](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh) · [Source](https://github.com/cdkcyxws/runrill/blob/v0.1.0/src/runrill/_model.py)
