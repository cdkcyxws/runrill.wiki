[English](https://github.com/cdkcyxws/runrill/wiki) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Home-zh)

# Runrill · 基于 Redis Streams 的异步任务队列

**0.1.0rc2** · 发行候选版 · Python 3.11+ · [PyPI](https://pypi.org/project/runrill/0.1.0rc2/) · [版本源码](https://github.com/cdkcyxws/runrill/tree/v0.1.0rc2)

Runrill 是基于 Redis Streams 的原生 `asyncio` 任务队列，适合需要跟踪进度的长任务。其他进程可凭任务编号订阅进度并读取结果。Worker 在执行时续租，崩溃后由接手的 Worker 回收未完成任务。在 Redis 数据集保留的前提下，队列采用至少一次投递，外部副作用需要业务幂等保护。

## 从这里开始

1. [快速开始](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh) — 在同一进程中投递、执行并核对结果。
2. [跨进程统计词频](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh) — 分进程执行，订阅进度，启动周期调度。
3. [进阶教程](https://github.com/cdkcyxws/runrill/wiki/Advanced-zh) — 复现故障，观察重试，取消任务并重投死信。
4. [FastAPI 集成](https://github.com/cdkcyxws/runrill/wiki/FastAPI-zh) — 返回 HTTP 202，随后通过独立请求查询结果。

## Python API 索引

以下 18 个名称均由 [`runrill`](https://github.com/cdkcyxws/runrill/blob/v0.1.0rc2/src/runrill/__init__.py) 导出。

|参考页|公共名称|
|---|---|
|[应用与连接配置](https://github.com/cdkcyxws/runrill/wiki/Configuration-zh)|`Runrill`|
|[注册与投递](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh)|`Task`, `EnqueueOptions`|
|[任务状态与进度](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh)|`Job`, `TaskContext`, `Progress`, `Status`|
|[Worker 执行器](https://github.com/cdkcyxws/runrill/wiki/Worker-zh)|`Worker`|
|[周期调度](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh)|`Scheduler`|
|[异常与原因码](https://github.com/cdkcyxws/runrill/wiki/Errors-zh)|`RunrillError`, `ConfigurationError`, `InvalidPayload`, `IdempotencyConflict`, `QueueFull`, `JobNotFound`, `JobCancelled`, `JobFailed`, `LeaseLost`|

## 运维与诊断

- [命令行参考](https://github.com/cdkcyxws/runrill/wiki/CLI-zh) — 管理服务进程、查询状态、查看死信和重投。
- [生产部署](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh) — 选择 Redis 拓扑，规划容量、滚动升级与回退。
- [可靠性机制](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh) — 理解租约、故障恢复及业务幂等的必要性。
- [常见问题与排障](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh) — 排查任务停滞、进度缺失与重复执行。
