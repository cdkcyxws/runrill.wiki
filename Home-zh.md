[English](https://github.com/cdkcyxws/runrill/wiki) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Home-zh)

# Runrill · 基于 Redis Streams 的异步任务队列

**0.1.0rc2** · 发行候选版 · Python 3.11+ · [PyPI](https://pypi.org/project/runrill/0.1.0rc2/) · [版本源码](https://github.com/cdkcyxws/runrill/tree/v0.1.0rc2)

注册异步函数，投递 JSON 参数，保存任务编号。Worker 执行函数并记录返回值。**函数正常返回后，Worker 自动提交结果。** 只有调用方需要中间进度时才需主动上报。请按任务状态判断何时停止轮询。

## 从这里开始

1. [快速开始](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh) — 在同一进程中投递、执行并核对结果。
2. [基础教程](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh) — 分进程执行，订阅进度，启动周期调度。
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
- [生产部署](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh) — 选择 Redis 拓扑，规划容量与停机流程。
- [可靠性机制](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh) — 理解租约、故障恢复及业务幂等的必要性。
- [常见问题与排障](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh) — 排查任务停滞、进度缺失与重复执行。
