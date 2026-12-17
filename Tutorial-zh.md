[English](https://github.com/cdkcyxws/runrill/wiki/Tutorial) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh)

# 在独立 Worker 中统计词频

先完成 [快速开始](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh)。所有终端使用同一目录、Python 环境和 Redis 地址。两个进程导入同一个模块，确保注册表、命名空间、队列和分区数一致。

## 1 · 共享模块 `demo.py`

```python
import asyncio
import os
from collections import Counter

from runrill import Runrill, Scheduler, TaskContext

queue = Runrill(
    os.getenv("RUNRILL_REDIS_URL", "redis://127.0.0.1:6379/0"),
    namespace=os.getenv("RUNRILL_DEMO_NAMESPACE", "wiki_demo"),
    queue="reports",
)

@queue.task(timeout=15)
async def count(ctx: TaskContext, words: list[str]) -> dict[str, int]:
    await ctx.update_progress(25, "reading", stage="input")
    result = dict(Counter(words))
    await ctx.update_progress(100, stage="done")
    return result

@queue.task()
async def tick():
    print("tick", flush=True)

clock = Scheduler(queue)
clock.add("demo_tick", "tick", interval=5)

async def submit():
    async with queue:
        job = await count.enqueue(["tea", "tea", "rice"])
        print(job.id, flush=True)
        handle = queue.get_job(job.id)
        async with asyncio.timeout(20):
            async for update in handle.watch():
                print(update.revision, update.percent, update.stage)
        print(await handle.result(timeout=5))
        print((await handle.history())[-1]["reason"])

if __name__ == "__main__":
    asyncio.run(submit())
```

首个参数标注了 `TaskContext`，由 Worker 注入，投递时只传单词列表。入口保护避免 CLI 创建子进程并导入模块时重复投递。如果设置 `RUNRILL_DEMO_NAMESPACE` 隔离多次运行，务必在所有终端使用同一个值。

## 2 · 在终端 A 启动消费者

```sh
python -m runrill worker demo:queue --concurrency 4
```

等待 `started` 事件。在当前目录运行可让 Python 找到 `demo`。禁止导入远程请求指定的模块。

## 3 · 在终端 B 投递

```sh
python demo.py
```

记下以 `reports.` 开头的编号。应依次看到修订号 1 和 2、进度 25% 和 100%，随后是 `{'rice': 1, 'tea': 2}` 和 `succeeded`。即使订阅前任务已结束，仍能读取保留窗口中的事件。保存最后的修订号可恢复订阅。最终结果需单独查询。

## 4 · 在终端 C 运行周期调度

```sh
python -m runrill scheduler demo:clock
```

新建调度时，终端 A 约五秒后打印 `tick`，有可用容量时按间隔继续输出。仅注册调度不会开始投递。先用 Ctrl+C 停止调度器，再停止 Worker。一次性延迟任务只需 Worker。

**继续阅读** · [进阶教程](https://github.com/cdkcyxws/runrill/wiki/Advanced-zh) · [任务状态与进度](https://github.com/cdkcyxws/runrill/wiki/Jobs-zh) · [命令行参考](https://github.com/cdkcyxws/runrill/wiki/CLI-zh) · [周期调度](https://github.com/cdkcyxws/runrill/wiki/Scheduler-zh)
