[English](https://github.com/cdkcyxws/runrill/wiki/Tutorial) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh)

# Count word frequency in a separate worker

Follow [Quickstart](https://github.com/cdkcyxws/runrill/wiki/Quickstart) first. Use the same directory, Python environment and Redis URL in every terminal. Here, both processes import one module so their registry, namespace, queue and partition count agree.

## 1 · Shared module — `demo.py`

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

The first annotated argument is injected by the worker. Pass only the word list. The main guard keeps imports free of submissions, including when the CLI spawns children. If you set `RUNRILL_DEMO_NAMESPACE` to isolate a run, use the same value in each terminal.

## 2 · Start the consumer in terminal A

```sh
python -m runrill worker demo:queue --concurrency 4
```

Wait for the `started` event. Running from this directory makes `demo` importable. Never load a module supplied by a remote request.

## 3 · Submit in terminal B

```sh
python demo.py
```

Save the ID starting with `reports.`. Expect revisions 1 and 2 with 25% and 100%, then `{'rice': 1, 'tea': 2}` and `succeeded`. A consumer may finish before the producer starts watching. Retained events still replay. Save the last revision to resume. Always check the result separately.

## 4 · Add recurring work in terminal C

```sh
python -m runrill scheduler demo:clock
```

On a fresh schedule, terminal A prints `tick` after about five seconds and then once per interval while capacity is available. Registering a schedule alone starts nothing. Stop the scheduler first with Ctrl+C, then the worker. A delayed one-off submission needs only the worker.

**Next** · [Retries and recovery](https://github.com/cdkcyxws/runrill/wiki/Advanced) · [Job & progress](https://github.com/cdkcyxws/runrill/wiki/Jobs) · [CLI reference](https://github.com/cdkcyxws/runrill/wiki/CLI) · [Scheduler](https://github.com/cdkcyxws/runrill/wiki/Scheduler)
