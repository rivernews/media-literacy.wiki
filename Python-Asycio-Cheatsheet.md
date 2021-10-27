Different ways to kick off async workloads

```Python 
async def async_method():
    pass

await other_async_method_blocking()

# https://stackoverflow.com/questions/62528272/what-does-asyncio-create-task-do
started_task = asyncio.create_task(async_method())
# do other I/O bound stuff
await started_task # i.e. block (join) later when needed
# join multiple started task - https://docs.python.org/3/library/asyncio-task.html

result_or_exception_list = await asyncio.gather(
    async_method_00(),
    async_method_01(),
    async_method_02(),
    return_exceptions=True
)
# e.g. result_or_exception_list = [result, Exception, result]
# https://stackoverflow.com/questions/30361824/asynchronous-exception-handling-in-python
# https://stackoverflow.com/questions/54987361/python-asyncio-handling-exceptions-in-gather-documentation-unclear
```

## See also

```python
async def async_func():
    asyncio.sleep(1)

for task in asyncio.as_completed([async_func, async_func, async_func])
    await task
```

- [SO](https://stackoverflow.com/questions/56161595/how-to-use-async-for-in-python)

## Using Asyncio in Lambda

See [this SO answer](https://stackoverflow.com/a/56124007/9814131). Some reported that `asyncio.run()` did not work - will get error.