[English](https://github.com/cdkcyxws/runrill/wiki/FastAPI) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/FastAPI-zh)

# 用 FastAPI 返回任务编号

**POST** 接收两个整数并返回 HTTP 202。**GET** 读取快照，无需保持请求等待执行完成。独立 CLI Worker 消费同一 Redis 队列。FastAPI 和 Uvicorn 仅为接入方依赖。

## 1 · 准备本地示例

先完成 [快速开始](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh)，各终端使用同一目录和 Redis 地址。此示例已使用 FastAPI 0.168.0 和 Uvicorn 0.56.0 验证。

```sh
python -m pip install --index-url https://pypi.org/simple/ fastapi uvicorn
```

保存为 `api.py`。每个进程独立管理连接。Web 进程在 FastAPI 生命周期内启动和关闭队列。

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

## 2 · 启动两个进程

终端 A，启动消费者

```sh
python -m runrill worker api:queue
```

终端 B，启动 HTTP 服务

```sh
python -m uvicorn api:api --host 127.0.0.1 --port 8000
```

## 3 · 调用两个接口

保存为 `request_job.py`，在第三个终端运行。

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

应看到 `succeeded`、结果 `42` 及最后一次上报的进度 `50`。完成不会自动补报 100%。用 Ctrl+C 依次停止 Uvicorn 和 Worker。

**对外开放之前**，请认证请求并通过服务端归属记录逐任务授权。编号不具备访问控制能力。限制输入和轮询频率，处理 Redis 故障，为重试的 POST 使用按租户隔离的幂等键。状态和进度分两次读取，可能反映不同瞬间。

[注册与投递](https://github.com/cdkcyxws/runrill/wiki/Tasks-zh) · [生产部署](https://github.com/cdkcyxws/runrill/wiki/Deployment-zh) · [常见问题与排障](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)
