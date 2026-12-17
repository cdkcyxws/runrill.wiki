[English](https://github.com/cdkcyxws/runrill/wiki/Quickstart) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh)

# Run your first job

**Runrill 0.1.0** · Python 3.11+ · Redis Streams · [PyPI](https://pypi.org/project/runrill/0.1.0/)

Use an empty directory, an activated virtual environment and a dedicated writable Redis instance. These guides use a local standalone Redis at `127.0.0.1:6379` (DB 0). For another endpoint, set `RUNRILL_REDIS_URL` in each terminal. The examples read this variable explicitly. Runrill does not read it for you.

## 1 · Install Runrill

```sh
python -m pip install runrill
```

The only direct runtime dependency is `redis>=8.1,<9`. Runrill does not install a Redis server. To reproduce this guide with the same version, use `python -m pip install runrill==0.1.0`.

## 2 · Save as `quick.py`

```python
import asyncio
import os
from uuid import uuid4

from runrill import Runrill, Status, Worker

async def main():
    url = os.getenv("RUNRILL_REDIS_URL", "redis://127.0.0.1:6379/0")
    async with Runrill(url, namespace=uuid4().hex) as app:
        @app.task()
        async def total(values: list[int]) -> int:
            return sum(values)

        job = await total.enqueue([10, 20, 12])
        print(await job.status())
        worker = Worker(app)
        runner = asyncio.create_task(worker.run())
        try:
            print(await job.result(timeout=10))
            assert await job.status() == Status.SUCCEEDED
            assert await job.progress() is None
        finally:
            worker.stop()
            await runner

if __name__ == "__main__":
    asyncio.run(main())
```

## 3 · Run and inspect

```sh
python quick.py
```

Expected output, in order, is `queued` and `42`. The producer only enqueues. The worker calls the registered coroutine and commits its return value. Success does not require a progress update. The timeout bounds this caller’s wait, not the running job.

The random namespace keeps repeated runs independent. Redis retains queue metadata, so use a disposable instance. A separate worker needs a **shared** namespace. See [Word frequency across processes](https://github.com/cdkcyxws/runrill/wiki/Tutorial) for a two-terminal setup or [FAQ & troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting) if the result times out.
