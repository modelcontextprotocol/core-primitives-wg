# Decision: Representing Tasks in Typed Tool Results (`T` vs. `Async[T]`)

**Contributors:** @kurtisvg  
**Last Updated:** Dec 14, 2026

## Decision Needed

In **Programmatic Tool Calling (PTC)**, how should generated tool stubs represent MCP
tools that may execute as tasks?

- **Option A (Selective `Async[T]`):** Return `Async[T]` only for tools declared as
  potentially long-running or task-capable, and return `T` for all other tools.
- **Option B (Uniform `Async[T]`):** Return `Async[T]` for every tool call, regardless
  of whether the tool returns an immediate result or creates a task.

Here, `Async[T]` denotes an asynchronous return type wrapping the tool's output type
`T`, such as a Python coroutine (`async def ... -> T`), a TypeScript `Promise<T>`, or
an explicit `Task[T]` handle.

## Context

Two MCP efforts define separate halves of a tool call without specifying how they meet
in PTC:

1. **[Unified Typed Tool Results](https://github.com/modelcontextprotocol/core-primitives-wg/pull/3)**
   requires an `outputSchema` on every `Tool` and replaces `content` and
   `structuredContent` with `result` and `resultSchema`. A PTC runtime uses
   `Tool.outputSchema` to generate typed function stubs returning `T` before the model
   writes code.
2. **[MCP Tasks Extension (SEP-2663)](https://modelcontextprotocol.io/seps/2663-tasks-extension)**
   lets a server respond to any `tools/call` with either an immediate `CallToolResult`
   (`resultType: "complete"`) or a durable `CreateTaskResult` (`resultType: "task"`).
   The server decides per request. SEP-2663 removed tool-level `execution.taskSupport`,
   so `Tool` has no standard field showing whether a tool may create a task. The final
   `CallToolResult` arrives later via `tasks/get` or `notifications/tasks`.

### Why This Is a Type-System Decision

For PTC, returning `Async[T]` instead of `T` is **fundamentally a return-type change**,
not a hidden transport detail. A caller cannot read fields or iterate over an
`Async[T]` the way it uses a `T`. Every call site must change how it invokes and
unwraps the value.

Because a generated stub commits to one static return type before the model writes
code, the PTC runtime cannot simply mirror SEP-2663's per-request polymorphism without
forcing every call site to branch on a union (`T | Task[T]`).

### Why Not Hide Tasks Behind Synchronous `T` Wrappers?

SEP-2663 notes that existing clients can poll `tasks/get` internally and return only
the final `CallToolResult`. In PTC, hiding tasks behind blocking `T` stubs breaks
long-running workflows:

- Sequential loops over a blocking stub serialize multi-minute jobs into much longer
  waits.
- Blocking calls hit PTC sandbox timeouts and lose durable `taskId` handles for work
  that continues on the server.
- Model-authored code cannot inspect `statusMessage`, apply per-call timeouts, or
  cancel unneeded work with `tasks/cancel`.

Because transparent blocking fails for long-running work, the practical choice is
between **Option A (Selective `Async[T]`)** and **Option B (Uniform `Async[T]`)**.

## The Key Differentiator: How Types Shape Model-Authored Code

The main difference between Option A and Option B is whether the return type tells the
model that a call may be long-running. That signal changes concrete coding decisions:

- **Concurrency:** When a tool returns `T`, a sequential `for` loop is clear and cheap.
  When a tool's type signals long-running work, the model runs independent calls
  concurrently (for example, with `asyncio.gather` or `Promise.all`).
- **Ordering and cost control:** When the type distinguishes cheap lookups from
  expensive operations, the model runs validation and lookup calls first. It also
  avoids placing long-running calls inside inner loops or naive retries.
- **Timeouts and cancellation:** For potentially long-running calls, the model can set
  wait limits, race alternatives, or cancel remaining work when an earlier check fails.
- **Detaching across sandbox limits:** When a call may outlive the PTC sandbox, the
  model can start the task and return or save its handle instead of waiting until
  timeout.

## Option A: Selective `Async[T]`

Only tools declared as potentially long-running or task-capable return `Async[T]`. Fast
tools return `T` directly.

```python
# Generated stubs distinguish fast lookups (T) from potentially long-running calls (Async[T])
def list_regions() -> list[str]: ...
async def generate_region_report(*, region: str) -> Report: ...

regions = list_regions()
reports = await asyncio.gather(
    *(generate_region_report(region=region) for region in regions)
)
```

To generate selective stubs from `tools/list`, MCP must add a tool-level declaration or
hint on `Tool` (for example, whether a tool may create tasks or may be long-running).
At runtime, an `Async[T]` wrapper resolves immediately if the server returns
`CallToolResult`. If a tool typed as `T` unexpectedly returns `CreateTaskResult`, the
runtime must define a fallback such as transparent polling or an error.

### Pros

- **Clear type signal for the model:** Return types immediately tell the model which
  tools may be long-running and deserve concurrency, timeouts, or careful ordering.
- **Less boilerplate for fast tools:** In languages with async function coloring such
  as Python, scripts calling fast tools stay simple and avoid `await` on every line.
- **Preserves distinction in TypeScript:** Even where all I/O returns `Promise<T>`,
  returning `Task<T>` selectively separates durable jobs from brief RPCs.

### Cons

- **Conflicts with SEP-2663's `Tool` contract:** SEP-2663 deliberately removed
  tool-level `execution.taskSupport` so servers can decide per request without
  upfront tool classification.
- **Breaking type evolution:** Because `T` and `Async[T]` are incompatible return
  types, moving a tool from `T` to `Async[T]` breaks generated code and cached stubs.
- **Runtime mismatch edge case:** Under load or large inputs, a tool typed as `T` may
  still return `CreateTaskResult`, creating a gap between static types and wire
  behavior.

## Option B: Uniform `Async[T]`

Every generated tool stub returns `Async[T]`, whether the tool completes in 20 ms or
runs as a 20-minute durable task.

```python
# Generated stubs type every tool as Async[T]
async def list_regions() -> list[str]: ...
async def generate_region_report(*, region: str) -> Report: ...

regions = await list_regions()
reports = await asyncio.gather(
    *(generate_region_report(region=region) for region in regions)
)
```

No per-tool task field is required on `Tool`. Every PTC wrapper handles both
`resultType: "complete"` and `resultType: "task"` uniformly behind the same `Async[T]`
return type.

### Pros

- **Matches SEP-2663 directly:** Any tool can return `CallToolResult` or
  `CreateTaskResult` per request without changing `Tool` definitions.
- **Non-breaking server evolution:** A server can convert a previously fast tool into a
  task-backed tool without breaking generated stubs or call sites.
- **Uniform concurrency model:** Model-authored code can parallelize any set of tool
  calls, including moderately slow non-task RPCs, with one consistent pattern.

### Cons

- **Erases the long-running signal from types:** A 20 ms lookup (`get_user`) and a
  20-minute durable job (`run_warehouse_export`) have identical return types. The model
  must rely on tool names, descriptions, or separate hints to decide when to
  parallelize, bound wait times, or detach work.
- **Async boilerplate in colored languages:** In Python, every tool call requires
  `await` even in simple scripts with no long-running work.
- **Does not separate brief RPCs from durable tasks:** In TypeScript, every remote call
  is already `Promise<T>`. Typing every MCP tool as `Promise<T>` still hides which
  calls carry durable `taskId` handles, TTLs, and cancellation.

## Comparison

| Dimension | Option A: Selective `Async[T]` | Option B: Uniform `Async[T]` |
| :--- | :--- | :--- |
| **PTC return types** | `T` for fast tools, `Async[T]` for task-capable tools | `Async[T]` for every tool |
| **Type signal for long-running work** | Strong — built directly into the function signature | None — requires separate descriptions or hints |
| **Compatibility with SEP-2663 `Tool`** | Requires adding tool-level metadata or hints | Works with current SEP-2663 `Tool` definitions |
| **Server evolving a tool to use tasks** | Breaking type change (`T` -> `Async[T]`) for callers | Non-breaking — signature stays `Async[T]` |
| **Polymorphic wire mismatch risk** | Possible if a `T`-typed tool returns `CreateTaskResult` | None — every wrapper accepts both wire shapes |
| **Boilerplate in Python** | Low for fast tools | Higher (`await` on every tool call) |
| **Behavior in TypeScript** | Distinguishes `Promise<T>` vs. `Task<T>` (if handles are used) | Natural fit for `Promise<T>`, but hides durability |

## Shared Requirements (Independent of Option A or B)

Either option should:

- Keep `Tool.outputSchema` focused on the eventual application value (`T`), rather than
  embedding task envelope schemas inside `outputSchema`.
- Handle both `resultType: "complete"` and `resultType: "task"` safely at runtime.
- Map task terminal states explicitly onto Unified Typed Tool Results error handling:
  `completed` with `isError: false` returns `T`, `completed` with `isError: true`
  surfaces a tool error to the model, `failed` surfaces a JSON-RPC error, and
  `cancelled` has defined sandbox behavior.
- Define how `input_required` pauses (elicitation or sampling) behave during a PTC run.
- Account for both Python (sync vs. `async`) and TypeScript (all remote I/O is
  `Promise`).

## Follow-On Questions

1. **Awaitable vs. `Task[T]` handle:** Should `Async[T]` be a plain language awaitable
   (`async def ... -> T` / `Promise<T>`) or an explicit handle (`Task[T]` exposing
   `task_id`, `status`, `status_message`, `cancel()`, and `await`)?
2. **Non-type hints under Option B:** If we choose Option B, should MCP add an optional
   latency or task-likelihood annotation on `Tool` so the model still receives a signal
   without changing the return type?
3. **Runtime fallback under Option A:** If we choose Option A and a tool typed as `T`
   returns `CreateTaskResult`, should the PTC wrapper poll transparently, raise an
   error, or fail validation?
4. **Sandbox lifetime and detachment:** When a task may run longer than the PTC sandbox
   timeout, how does model-authored code detach and return a `taskId` to the host?
5. **`input_required` ownership:** Should the host fulfill task elicitation and sampling
   transparently outside the sandbox, or should PTC code observe the paused state?

## Related Artifacts

- [Tool Result Shape Problem Statement](https://github.com/modelcontextprotocol/core-primitives-wg/pull/2)
  (`core-primitives-wg#2`)
- [Proposal: Unified Typed Tool Results](https://github.com/modelcontextprotocol/core-primitives-wg/pull/3)
  (`core-primitives-wg#3`)
- [MCP Tasks Extension Specification (`2026-07-28`)](https://tasks.extensions.modelcontextprotocol.io/specification/2026-07-28/tasks)
- [SEP-2663: Tasks Extension](https://modelcontextprotocol.io/seps/2663-tasks-extension)
- [SEP-1686: Tasks](https://modelcontextprotocol.io/seps/1686-tasks) (earlier
  `2025-11-25` design that included tool-level `execution.taskSupport`)
