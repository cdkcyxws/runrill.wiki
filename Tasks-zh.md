[English](https://github.com/cdkcyxws/runrill/wiki/Tasks) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh)

# 注册与投递任务

生产者在写入前查找已注册任务并绑定参数。Worker 收到消息后在本地重新查找名称。两端应部署相同定义，Redis 不传输函数对象。

## `Runrill.task` 返回装饰器

`app.task(*, name=None, context=None, timeout=None, max_retries=0, retry_delay=1)`

将返回的装饰器应用于 `async def` 函数得到 `Task`。即使没有配置项也需要括号。注册是同步的，同名重复注册抛出 `ConfigurationError`。位置参数和关键字参数按函数签名检查，不会运行时强制校验业务类型注解。

|选项|默认值|规则|
|---|---|---|
|`name: str`|`None`|默认取函数名，须匹配 `[A-Za-z0-9_-]{1,64}`。|
|`context: bool`|`None`|自动识别 `TaskContext` 类或字符串注解 `TaskContext`、`runrill.TaskContext`。True 强制注入，False 禁用。启用时需预留首个位置参数，已识别的上下文注解不能出现在其他位置。|
|`timeout: float`|`None`|默认无执行期限。传正数时以 asyncio 取消机制限制每次尝试。|
|`max_retries: int`|`0`|0–50 次**额外**重试，仅用于 `handler_error` 和 `timeout`。租约恢复单独计算。|
|`retry_delay: float`|`1`|首次重试延迟，舍入为毫秒，最低 1 毫秒。每次翻倍，封顶 86400 秒。|

以上正时长接受内置整数或浮点数，最多 315360000 秒，不接受布尔值。超时依赖协作式取消，阻塞事件循环还会阻塞心跳。

## `Task` 与 `Runrill.enqueue`

- `await task.enqueue(*args, **kwargs) → Job[R]` 将**全部**参数作为业务输入。省略注入的上下文。即使关键字名为 `options` 也传给业务函数。
- `await app.enqueue(name, args=(), kwargs=None, *, options=None) → Job[Any]` 接收注册名、转为列表的参数序列、复制为字典的关键字映射和可选的 `EnqueueOptions`。默认关键字参数为空字典。需要延迟或幂等时采用这种形式。
- 装饰器构造并注册 `Task(app, fn, name, context, timeout, max_retries, retry_delay)`。直接构造需提供全部参数，且不会注册。可读取 `app`、`fn`、`name`、`signature`、`context`、`timeout`、`max_retries` 和 `retry_ms`。直接调用底层协程会绕过队列。

## `EnqueueOptions(idempotency_key=None, delay=None, run_at=None)`

不可变。时机和幂等键在使用时校验，单独创建对象不能验证完整请求。

|字段|可用值|
|---|---|
|`idempotency_key`|可选，UTF-8 编码 1–256 字节的字符串。作用域为命名空间和队列。省略时每次创建新任务。|
|`delay`|从 Redis 当前时间起算的相对秒数。None 或数值零立即投递，其他值按上述正时长约束并向上取整至毫秒。|
|`run_at`|带时区的 datetime。不能同时传入 `delay`，即使值为零也不行。已到期的任务立即入队。|

`timing() → tuple[int, int]` 返回毫秒数和相对时间标志。绝对时间向上取整至 Unix 毫秒，标志为 0。相对时间标志为 1，立即投递对应 `(0, 1)`。

在保留期内，同一键、序列化请求、父任务编号及时间参数返回已有任务，即使它已经失败。指纹变化抛出 `IdempotencyConflict`。重复相同相对延迟不会推迟原任务。新的业务操作应使用新键。分区满时新投递抛出 `QueueFull`。

## JSON 约束

仅支持 `None`、布尔值、字符串、整数、有限浮点数、列表和字符串键字典。日期、UUID、数据内的元组及自定义对象要先转换。请求整体（名称、位置和关键字参数）与返回值分别限制在按键排序、紧凑编码后的 262144 个 UTF-8 字节以内。根深度为 0，最深 32 层，包含请求外层。非法输入引发 `InvalidPayload`，非法返回值使任务失败。

[进阶教程](https://github.com/cdkcyxws/runrill/wiki/Advanced-zh) · [任务状态与进度](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh) · [异常与原因码](https://github.com/cdkcyxws/runrill/wiki/Errors-zh) · [Source](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/_app.py)
