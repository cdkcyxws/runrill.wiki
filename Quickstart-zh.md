[English](https://github.com/cdkcyxws/runrill/wiki/Quickstart) · [简体中文](https://github.com/cdkcyxws/runrill/wiki/Quickstart-zh)

# 运行第一个任务

**Runrill 0.1.0rc2** · Python 3.11+ · Redis Streams · [PyPI](https://pypi.org/project/runrill/0.1.0rc2/)

请在空目录和已激活的虚拟环境中操作，准备可写的专用测试 Redis。教程默认使用本机 `127.0.0.1:6379` 的单机 Redis（DB 0）。使用其他地址时，请在每个终端中设置 `RUNRILL_REDIS_URL`。这是示例显式读取的变量，Runrill 不会自动读取。

## 1 · 安装发行候选

```sh
python -m pip install --index-url https://pypi.org/simple/ "runrill==0.1.0rc2"
```

唯一直接运行依赖为 `redis>=8.1,<9`。需另行准备 Redis 服务。试用期间建议固定版本。

## 2 · 保存为 `quick.py`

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

## 3 · 运行并验证

```sh
python quick.py
```

应依次输出 `queued` 和 `42`。生产者只负责投递，Worker 执行注册的协程并提交返回值。即使不报告进度也会自动完成。这里的超时只限制调用者等待结果的时间。

随机命名空间能隔离每次运行，但 Redis 会保留队列元数据，请使用可丢弃的测试实例。跨进程时必须**共享**命名空间。下一步阅读 [基础教程](https://github.com/cdkcyxws/runrill/wiki/Tutorial-zh)，等待超时请参考 [常见问题与排障](https://github.com/cdkcyxws/runrill/wiki/Troubleshooting-zh)。
