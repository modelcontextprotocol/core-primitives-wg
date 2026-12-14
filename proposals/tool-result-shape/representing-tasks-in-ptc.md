# How Should We Represent Tasks in PTC?

**Contributors:** @kurtisvg  
**Last Updated:** Dec 14, 2026

## Context

[Unified Typed Tool Results](https://github.com/modelcontextprotocol/core-primitives-wg/pull/3)
gives every `Tool` an `outputSchema` (`T`) so **Programmatic Tool Calling (PTC)**
runtimes can generate typed function stubs before the model writes code. At the same
time, the [MCP Tasks Extension (SEP-2663)](https://modelcontextprotocol.io/seps/2663-tasks-extension)
lets a server respond to any `tools/call` with either an immediate `CallToolResult` or
a durable `CreateTaskResult`. SEP-2663 removed tool-level `execution.taskSupport`, so
`Tool` carries no standard field indicating whether a tool may create a task.

For PTC, returning `Async[T]` or `Task[T]` instead of `T` is fundamentally a
return-type change, not a hidden transport detail. Hiding tasks behind blocking `T`
calls breaks long-running workflows by serializing loops and hitting sandbox timeouts.
The return type also determines whether the model can tell a 20 ms lookup from a
20-minute job before writing code.

## What PTC Code Needs to Do With a Task

When a tool call executes as an MCP task, model-authored code may need to:

- **Block on results:** Wait for one task or run multiple tasks concurrently with a
  timeout.
- **Check status and poll:** Inspect whether a task is `working`, `input_required`,
  `completed`, `failed`, or `cancelled`, and read `statusMessage`.
- **Cancel:** Send `tasks/cancel` when an earlier check fails or a deadline expires.
- **Detach:** Capture `taskId` and return or store it when a task outlives the PTC
  sandbox.

## Option 1: Selective `Async[T]`

Only tools declared as potentially long-running or task-capable return a
language-native awaitable (`async def ... -> T` in Python, `Promise<T>` in TypeScript).
Fast tools return `T` directly.

```python
# Generated stubs
def list_regions() -> list[str]: ...
async def generate_region_report(*, region: str) -> Report: ...
```

### Block on results

```python
# Single call
report = await generate_region_report(region="us-east")

# Concurrent calls with a timeout
regions = list_regions()
reports = await asyncio.wait_for(
    asyncio.gather(*(generate_region_report(region=r) for r in regions)),
    timeout=120,
)
```

### Check status and poll

Not supported directly. A coroutine hides `status`, `statusMessage`, and `tasks/get`
behind the runtime's internal polling loop.

### Cancel

Supported indirectly if the PTC runtime translates local task cancellation into
`tasks/cancel`.

```python
job = asyncio.create_task(generate_region_report(region="us-east"))
job.cancel()
```

### Detach

Only works in a stateful sandbox (such as a persistent REPL) that keeps the same event
loop alive across `execute` calls. Because Python coroutines are lazy, code must
schedule the call with `asyncio.create_task(...)` before the first `execute` finishes.
In ephemeral sandboxes, the in-memory task cannot survive exit or serialize to a
durable `taskId`.

```python
# Execute 1 (stateful REPL only): schedule so tools/call starts immediately
job = asyncio.create_task(generate_region_report(region="us-east"))

# Execute 2 (same live sandbox): await the in-memory task
report = await job
```

## Option 2: Uniform `Async[T]`

Every generated tool stub returns a language-native awaitable (`async def ... -> T` or
`Promise<T>`), regardless of whether the tool completes immediately or creates a task.

```python
# Generated stubs — fast lookups and long-running jobs have the same return type
async def list_regions() -> list[str]: ...
async def generate_region_report(*, region: str) -> Report: ...
```

### Block on results

Uses the same `await` and `asyncio.gather` patterns as Option 1, except fast tools also
require `await` and carry no type signal separating them from long-running tools.

```python
regions = await list_regions()
reports = await asyncio.wait_for(
    asyncio.gather(*(generate_region_report(region=r) for r in regions)),
    timeout=120,
)
```

### Check status and poll

Not supported directly. Fast RPCs and durable tasks share the same awaitable shape and
hide `status`, `statusMessage`, and `tasks/get`.

### Cancel

Supported indirectly if the PTC runtime translates local task cancellation into
`tasks/cancel`.

```python
job = asyncio.create_task(generate_region_report(region="us-east"))
job.cancel()
```

### Detach

Same limitation as Option 1. A stateful sandbox can hold an in-memory `asyncio.Task` (or
`Promise` in TypeScript) across `execute` calls, while ephemeral sandboxes lose pending
tasks on exit and cannot serialize a durable `taskId`.

```python
# Execute 1 (stateful REPL only)
job = asyncio.create_task(generate_region_report(region="us-east"))

# Execute 2 (same live sandbox)
report = await job
```

## Option 3: Awaitable `Task[T]` Object

Task-backed tools return a first-class `Task[T]` object that implements `Awaitable[T]`
and wraps `Tool.outputSchema` as `T`. When a server returns an immediate
`CallToolResult`, the runtime returns an already-completed `Task[T]`.

```python
# Generated stubs
class Task(Awaitable[T]):
    task_id: str
    status: Literal["working", "input_required", "completed", "cancelled", "failed"]
    status_message: str | None
    def poll(self) -> Self: ...
    def cancel(self) -> None: ...
    def __await__(self) -> Generator[Any, None, T]: ...

def list_regions() -> list[str]: ...
def generate_region_report(*, region: str) -> Task[Report]: ...
```

In Python, the stub is `def` (not `async def`) so calling it returns a `Task[Report]`
handle that callers can either inspect or `await` directly. In JavaScript and
TypeScript, `Promise` recursively unwraps nested thenables, so returning
`Promise<Task<T>>` with a `.then()` method would skip the handle and resolve straight
to `T`. A JS/TS runtime must either return `Task<T>` synchronously (with async
`getTaskId()` and `poll()`) or keep `Task<T>` non-thenable with `await task.wait()`.

### Block on results

```python
# Single call
report = await generate_region_report(region="us-east")

# Concurrent calls with a timeout
tasks = [generate_region_report(region=r) for r in list_regions()]
reports = await asyncio.wait_for(asyncio.gather(*tasks), timeout=120)
```

### Check status and poll

```python
task = generate_region_report(region="us-east")
task.poll()
print(f"{task.status}: {task.status_message}")
```

### Cancel

Maps directly to `tasks/cancel`.

```python
task = generate_region_report(region="us-east")
task.cancel()
```

### Detach

Works across both stateful and ephemeral sandboxes because `task.task_id` is a durable
string. Code can return or save `task_id` in one `execute` call and reconnect in a
later `execute` call, or let the host poll it.

```python
# Execute 1: start the task and return its durable ID
task = generate_region_report(region="us-east")
emit(task.task_id)

# Execute 2 (even in a fresh sandbox): reconnect by task_id and await
task = get_task(task_id)
report = await asyncio.wait_for(task, timeout=120)
```

## Comparison

| Capability / Property | Option 1: Selective `Async[T]` | Option 2: Uniform `Async[T]` | Option 3: Awaitable `Task[T]` Object |
| :--- | :--- | :--- | :--- |
| **Block on results** | Yes (`await`, `gather`, `wait_for`) | Yes (`await`, `gather`, `wait_for`) | Yes (`await`, `gather`, `wait_for`) |
| **Check status and poll** | No | No | Yes (`poll()`, `status`, `status_message`) |
| **Cancel (`tasks/cancel`)** | Indirect (via runtime cancel hook) | Indirect (via runtime cancel hook) | Direct (`task.cancel()`) |
| **Detach across executions** | Stateful REPL only (in-memory task) | Stateful REPL only (in-memory task) | Yes (durable `task.task_id` survives fresh sandboxes) |
| **Type signal for long-running work** | Python only (collapses in TS) | None | Both Python and TS (if selective) |
| **Fits SEP-2663 without `Tool` metadata** | No | Yes | Only if uniform |

## Related Artifacts

- [Tool Result Shape Problem Statement](https://github.com/modelcontextprotocol/core-primitives-wg/pull/2) (`core-primitives-wg#2`)
- [Proposal: Unified Typed Tool Results](https://github.com/modelcontextprotocol/core-primitives-wg/pull/3) (`core-primitives-wg#3`)
- [MCP Tasks Extension Specification (`2026-07-28`)](https://tasks.extensions.modelcontextprotocol.io/specification/2026-07-28/tasks)
- [SEP-2663: Tasks Extension](https://modelcontextprotocol.io/seps/2663-tasks-extension)
