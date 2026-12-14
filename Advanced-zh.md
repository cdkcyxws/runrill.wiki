[English](https://github.com/cdkcyxws/runrill/wiki/Advanced) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Advanced-zh)

# 重试、取消与死信重投

沿用 [快速开始](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh) 的环境。先分清三种容易混淆的操作。

|操作|任务身份|适用场景|
|---|---|---|
|以相同幂等键重复同一请求|键保留期间沿用原任务|投递响应丢失|
|自动重试|同一任务的新尝试|处理函数临时失败或执行超时|
|死信重投|新任务，保留失败父任务编号|操作者已修复失败原因|

## 构造可重复的故障

保存为 `recovery.py`。内存标志仅用于在单进程中展示依赖修复前后的差异，生产中应先修复实际依赖。示例设为单分区，便于查找死信。

```python
import asyncio
import os
from uuid import uuid4

from runrill import (EnqueueOptions, IdempotencyConflict, JobCancelled,
                     JobFailed, Runrill, TaskContext, Worker)

async def main():
    url = os.getenv("RUNRILL_REDIS_URL", "redis://127.0.0.1:6379/0")
    async with Runrill(url, namespace=uuid4().hex, partitions=1) as app:
        repaired = False

        @app.task(max_retries=1, retry_delay=0.1)
        async def process(ctx: TaskContext, value: int):
            await ctx.update_progress(10, stage="start")
            if not repaired:
                raise RuntimeError("offline")
            return value * 2

        opts = EnqueueOptions(idempotency_key="order-7", delay=0.2)
        job = await app.enqueue("process", [21], options=opts)
        duplicate = await app.enqueue("process", [21], options=opts)
        assert duplicate.id == job.id
        try:
            await app.enqueue("process", [22], options=opts)
        except IdempotencyConflict:
            print("conflict")

        later = await app.enqueue("process", [0], options=EnqueueOptions(delay=60))
        assert await later.cancel()
        try:
            await later.result(timeout=2)
        except JobCancelled:
            print("cancelled")

        worker = Worker(app)
        runner = asyncio.create_task(worker.run())
        try:
            try:
                await job.result(timeout=10)
            except JobFailed as exc:
                print(str(exc), len(await job.history()))
            assert job in await app.dead_letters()
            repaired = True
            child = await app.redrive(job.id, idempotency_key="repair-7")
            assert await child.parent_id() == job.id
            print(await child.result(timeout=10))
        finally:
            worker.stop()
            await runner

if __name__ == "__main__":
    asyncio.run(main())
```

```sh
python recovery.py
```

预期依次输出 `conflict`、`cancelled`、`handler_error 2` 和 `42`。失败记录不会保存原始异常消息。第二次尝试有自己的进度快照。重投复用原任务名和参数，不继承原延迟或尝试历史。

## 重复写入前

先确认先前尝试是否已改变外部状态。在目标系统使用稳定的业务编号，跨重投也保持一致。重投前持久化重投键，若响应丢失，同一次修复要复用该键。多分区队列应逐分区查询死信。

[可靠性机制](https://github.com/cdkcyxws/runrill/wiki/Reliability-zh) · [注册与投递](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh) · [任务状态与进度](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh) · [异常与原因码](https://github.com/cdkcyxws/runrill/wiki/Errors-zh)
