[English](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)

# 常见问题与排障

## 任务必须手动报告完成吗？

不需要。正常返回可编码的 JSON 值即可，Worker 在有效租约内提交结果。中间进度可选。成功任务可能没有进度，也可能最后仅上报了 50%。判断完成应看 `status()` 或 `result()`。参见 [FastAPI 集成](https://github.com/cdkcyxws/runrill/wiki/FastAPI-zh)。

## 为什么没有执行？

|现象|优先排查|
|---|---|
|`scheduled` 或 `retry_wait` 已到期|检查 Redis 时钟和 Worker 空闲容量。到期转移由 Worker 负责，周期调度器不能替代 Worker。|
|长期 `queued`|检查 Worker 存活状态、两端数据库、命名空间和队列。确认导入时没有各自生成随机命名空间。|
|取消后长期 `running`|检查处理函数是否阻塞事件循环或吞掉取消信号，再看心跳告警及可用于恢复的 Worker 容量。|
|周期任务未生成|单独启动调度器。检查 UTC、首次触发时刻、重叠策略、分区积压及调度 ID 一致性。|
|CLI 报 `service_failed`|检查可信模块路径、目标对象类型、依赖、Redis 访问和停机期限。避免在导入时执行业务。|

## 为什么任务执行了两次？

先对比任务编号。不同编号可能来自重复投递、幂等过期、周期任务或死信重投。同一编号则查看 `history()` 中的失败尝试和租约过期记录。两种路径都要保留业务幂等键。详见 [可靠性机制](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh)。

## 为什么进度不完整？

新尝试会清空快照，事件窗口只保留 100 条。按任务持久化已处理的修订号，并允许跳到快照。终态保留期过后，任务本身也可能消失。需长期审计时请单独存档。

## 可直接修改现有队列的分区数吗？

已有元数据绑定队列配置。停止投递、排空在途任务并切换至新命名空间。过渡期间用旧配置查询旧编号。参见 [生产部署](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh)。

## 能传任意 Python 对象或执行阻塞代码吗？

传递 JSON 数据或已注册处理函数可解析的引用。将 CPU 密集型和阻塞工作移出事件循环。asyncio 超时无法强制停止外部操作。输入与失败边界见 [注册与投递](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh) 和 [异常与原因码](https://github.com/cdkcyxws/runrill/wiki/Errors-zh)。

## 反馈问题时应提供什么？

提供版本、拓扑、脱敏配置、状态过程、尝试原因与最小复现。移除凭据、任务内容、令牌和内部地址。[问题反馈](https://github.com/cdkcyxws/runrill/issues)
