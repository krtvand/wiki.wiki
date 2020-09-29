## Waiting Primitives, Running Tasks Concurrently

*awaitable* `asyncio.gather(*aws, loop=None, return_exceptions=False)`

> **NOTE**: If return_exceptions is False, cancelling gather() after it
> has been marked done won’t cancel any submitted awaitables. For
> instance, gather can be marked done after propagating an exception to
> the caller, therefore, calling gather.cancel() after catching an
> exception (raised by one of the awaitables) from gather won’t cancel
> any other awaitables.

*coroutine* `asyncio.wait(aws, *, loop=None, timeout=None,
return_when=ALL_COMPLETED)`

Run awaitable objects in the aws set concurrently and block until the
condition specified by return_when.

Returns two sets of Tasks/Futures: (done, pending).

Usage:
```python
done, pending = await asyncio.wait(aws)
```


#### `asyncio.gather` vs `asyncio.wait`

asyncio.wait is more low level than asyncio.gather.

As the name suggests, asyncio.gather mainly focuses on gathering the
results. it waits on a bunch of futures and return their results in a
given order.

asyncio.wait just waits on the futures. and instead of giving you the
results directly, it gives done and pending tasks. you have to mannually
collect the values.

Moreover, you could specify to wait for all futures to finish or the
just the first one with wait.
