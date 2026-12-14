[English](https://github.com/cdkcyxws/runrill/wiki/FastAPI) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/FastAPI-zh)

# Return a job ID from FastAPI

**POST** accepts two integers and returns HTTP 202. **GET** reads a snapshot without holding the request open for completion. A separate CLI worker consumes the same Redis queue. FastAPI and Uvicorn are optional application dependencies.

## 1 · Prepare a local demo

Complete [Quickstart](https://github.com/cdkcyxws/runrill/wiki/Quickstart). Use one directory and the same Redis URL across terminals. The example was exercised with FastAPI 0.168.0 and Uvicorn 0.56.0.

```sh
python -m pip install --index-url https://pypi.org/simple/ fastapi uvicorn
```

Save as `api.py`. Each process owns its own connections. The FastAPI lifespan starts and closes the queue for the web process.

```python
import os
from contextlib import asynccontextmanager
from dataclasses import asdict

from fastapi import FastAPI, HTTPException
from runrill import (JobNotFound, QueueFull, Runrill, Status, TaskContext)

queue = Runrill(
    os.getenv("RUNRILL_REDIS_URL", "redis://127.0.0.1:6379/0"),
    namespace="wiki_api",
)

@queue.task()
async def add(ctx: TaskContext, a: int, b: int):
    await ctx.update_progress(50, stage="adding")
    return a + b

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with queue:
        yield

api = FastAPI(lifespan=lifespan)

@api.post("/jobs", status_code=202)
async def create(a: int, b: int):
    try:
        job = await add.enqueue(a, b)
    except QueueFull:
        raise HTTPException(503, "queue full") from None
    return {"id": job.id}

@api.get("/jobs/{job_id}")
async def lookup(job_id: str):
    try:
        job = queue.get_job(job_id)
    except ValueError:
        raise HTTPException(400, "invalid ID") from None
    try:
        state = await job.status()
        progress = await job.progress()
        data = {"status": state, "progress": asdict(progress) if progress else None}
        if state == Status.SUCCEEDED:
            data["result"] = await job.result(timeout=2)
        return data
    except JobNotFound:
        raise HTTPException(404, "unknown or expired") from None
```

## 2 · Start two processes

Terminal A, consumer

```sh
python -m runrill worker api:queue
```

Terminal B, HTTP server

```sh
python -m uvicorn api:api --host 127.0.0.1 --port 8000
```

## 3 · Exercise both routes

Save as `request_job.py` and run in a third terminal.

```python
import json
import time
from urllib.request import Request, urlopen

base = "http://127.0.0.1:8000/jobs"
with urlopen(Request(base + "?a=19&b=23", method="POST"), timeout=5) as r:
    assert r.status == 202
    job_id = json.load(r)["id"]

for _ in range(50):
    with urlopen(base + "/" + job_id, timeout=5) as r:
        data = json.load(r)
    if data["status"] in {"succeeded", "failed", "cancelled"}:
        print(data)
        assert data.get("result") == 42
        break
    time.sleep(0.2)
else:
    raise TimeoutError(job_id)
```

```sh
python request_job.py
```

Expect `succeeded`, result `42` and the last reported progress, `50`. Completion does not synthesize 100%. Stop Uvicorn and then the worker with Ctrl+C.

**Before exposing this API**, authenticate requests and authorize each job against a server-side ownership record. IDs are not access tokens. Bound input sizes and polling, handle Redis outages, and bind retried POSTs to a tenant-scoped idempotency key. Status and progress are separate reads and can describe slightly different instants.

[Task & enqueue](https://github.com/cdkcyxws/runrill/wiki/Tasks) · [Production deployment](https://github.com/cdkcyxws/runrill/wiki/Deployment) · [FAQ & troubleshooting](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting)
