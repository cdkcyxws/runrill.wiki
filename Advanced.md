[English](https://github.com/cdkcyxws/runrill/wiki/Advanced) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Advanced-zh)

# Retry, cancel and redrive

Use the environment from [Quickstart](https://github.com/cdkcyxws/runrill/wiki/Quickstart). This exercise separates three operations that often get confused.

|Operation|Identity|When to use it|
|---|---|---|
|Repeat the same submission|Same job while the key is retained|The enqueue response was lost|
|Automatic retry|Same job, another attempt|A transient handler failure or execution timeout|
|Redrive|New job linked to a failed parent|An operator has corrected the cause|

## A failure you can reproduce

Save as `recovery.py`. The in-memory flag simulates a repaired dependency in one process. In production, correct the external dependency before redriving. The one-partition queue makes the dead-letter lookup deterministic.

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

Expected lines are `conflict`, `cancelled`, `handler_error 2` and `42`. The exception message stays out of the stored failure. The second attempt has its own progress snapshot. Redriving reuses the original task name and arguments, not its delay or attempt history.

## Before repeating a write

Check whether an earlier attempt already changed external state. Use a stable business identifier at the destination, even across redrives. Persist the redrive key before issuing the request. Reuse it for the same repair if the response is lost. List all partitions when the queue has more than one.

[Reliability](https://github.com/cdkcyxws/runrill/wiki/Reliability) · [Task & enqueue](https://github.com/cdkcyxws/runrill/wiki/Tasks) · [Job & progress](https://github.com/cdkcyxws/runrill/wiki/Jobs) · [Exceptions](https://github.com/cdkcyxws/runrill/wiki/Errors)
