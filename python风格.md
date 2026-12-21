# AGENTS.md

## 1. Repository Layout & Dependency Direction
- Target Python 3.12+ with a clean `src/` package layout and a dedicated `tests/` directory.
- Keep module boundaries clear and orthogonal; dependencies must point strictly inward toward the core domain/protocol layer (no circular imports or upward dependencies).
- Keep modules focused and readable (prefer splitting files around ~250 lines when responsibilities diverge).

## 2. Verification & Quality Gates
- Before finishing any task, run the repository's configured formatter/linter, strict static type checker, and unit test suite (as configured in `pyproject.toml` or project scripts).
- Never claim checks passed without running them after your final edit.
- Never relax static type-checking strictness, lint rules, or test assertions to silence failures.

## 3. Scope & Pre-Code Design Alignment
- For small, localized fixes (< 30 min, single concern), implement directly with tests.
- For new features, cross-module changes, or architectural decisions:
  - Define and obey explicit **In scope / Out of scope** boundaries (e.g., in `proposal.md` or the task plan). Do not refactor unrelated modules or add unrequested features.
  - Align on the technical design (e.g., `design.md`) before writing implementation code.
  - Include a short `## Python Design Notes` section in the design doc covering: (1) core pattern/stdlib mechanism chosen, (2) rejected alternative and why, and (3) subtle Python pitfalls avoided.
  - Verify the final implementation against explicit acceptance scenarios and checklists before closing the task.

## 4. Python Design & Code Style Standard
Our codebase prioritizes high clarity, clean composability, and idiomatic Python:
shallow abstractions, restrained language idioms, strict type safety, and transparent readability for learning and maintenance.

### 4.1 Abstraction & Interfaces
- Prefer `typing.Protocol` (structural typing) for dependencies and pluggable collaborators; use `abc.ABC` only when sharing template-method logic across shallow hierarchies (max 2 levels).
- Follow "accept abstract (`collections.abc.Sequence`, `Mapping`, `Protocol`), return concrete (`list`, `dataclass`, `AsyncIterator`)".
- Enforce keyword-only arguments (`*`) for optional flags or configuration parameters beyond 2 positional args.
- YAGNI: if there is only one fixed call path, write a plain explicit function instead of inventing factories or wrappers.

### 4.2 Idiomatic Python (Standard Library First)
- Layer data containers cleanly using Python standard library primitives:
  - Immutable domain/boundary value objects: `@dataclass(frozen=True, slots=True)` with explicit validation in `__post_init__` (raising `ValueError` / `TypeError` on invalid input).
  - Plain dictionary state contracts: `typing.TypedDict`.
  - Lightweight fixed records: `typing.NamedTuple`.
  - String/symbolic enums: `enum.StrEnum`.
- Model paired setup/teardown resources with `contextlib.contextmanager` / `contextlib.asynccontextmanager` (`try ... yield ... finally`), and manage dynamic numbers of resources with `ExitStack` / `AsyncExitStack`.
- Model streaming outputs with `async def ... -> AsyncIterator[...]`.
- Prefer standard library idioms (`pathlib.Path`, `match/case`, comprehensions, `functools.partial`, `functools.wraps`, `itertools.batched`) over verbose boilerplate loops.
- NO black magic: avoid custom metaclasses, `__getattr__` proxies, hidden import-time side effects, or over-nested decorators that obscure control flow.

### 4.3 Control-Flow Patterns & Error Boundaries
- Choose patterns strictly by control-flow topology:
  - **Onion Middleware** (`(ctx, call_next)`): when wrapping execution for interception, short-circuiting, retries, or `try/except/finally` cleanup.
  - **Pipes or Explicit State Machines**: when transforming data sequentially or returning partial state updates step-by-step (never mutate shared input state in place; never assume an earlier step catches a later step's exception).
  - **Observer / EventBus**: when broadcasting read-only notifications to independent listeners (always isolate each listener with `try/except` and retain strong references to background `asyncio.Task`s so they are not garbage-collected).
  - **Strategy + Composite**: when decoupling minimal capability interfaces from swappable implementations or path-based routing.
- Enforce explicit boundary validation and explicit loop/recursion bounds (`max_turns` / `max_steps`).
- Never swallow exceptions silently; chain domain errors with `raise ... from err`.

### 4.4 Educational Clarity (Design-for-Learning)
- In design docs and key docstrings/comments, briefly state **why** a pattern or Python construct was chosen over its alternative (e.g., why `Protocol` over `ABC`, why `AsyncIterator`, or subtle pitfall prevention such as closure late-binding or `asyncio.Task` strong references). Do not write trivial comments that merely restate what a line does.
- Every design change must include deterministic, fast unit tests (via `Protocol` fakes/stubs, runnable offline in milliseconds) that clearly demonstrate both happy paths and failure boundaries.

## 5. Definition of Done
A task is complete only when:
1. Changes stay strictly within the agreed scope.
2. All configured lint, strict type-check, and unit test commands pass cleanly.
3. Public functions/classes have concise docstrings stating design rationale where non-obvious.
4. Any new or changed behavior is covered by deterministic unit tests.
