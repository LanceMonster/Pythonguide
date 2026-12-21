## Execution & Design Protocol

### Mode Gate (Design Before Code)
- Unless I explicitly say **"implement directly"**, **do NOT write full implementation code or modify files yet**.
- First output a concise, reviewable **Python Design Proposal** following the 7-section structure below, then stop and wait for my approval.

### Required Proposal Structure
1. **Intent & Scope**: 2–3 sentences defining the problem, followed by explicit **In Scope** and **Out of Scope** lists (strictly forbid unrequested refactors or adjacent features).
2. **Architecture & Control Flow**: List new/modified files (dependencies must point strictly inward toward `core/`), and map the lifecycle flow (`Setup/Assembly -> Runtime Execution -> Cleanup/Error`).
3. **Interface & Data Contracts (Signatures Only)**: Show core `Protocol`s, data containers, key function signatures (full type hints, keyword-only `*` beyond 2 positional args), and domain errors using `...` bodies—do NOT dump full implementations.
4. **Technical Decisions & Trade-offs**: For every non-obvious choice, state `Decision | Rejected Alternative | Rationale`. Match control-flow topology strictly:
   - *Onion Middleware* `(ctx, call_next)` for wrapping, short-circuiting, retries, or `try/except/finally` cleanup.
   - *Pipes / Explicit State Machines* for sequential transforms or partial state patches (never mutate shared input state in place).
   - *Observer / EventBus* for isolated read-only notifications (isolate listener exceptions; retain strong refs on background `asyncio.Task`s).
   - *Strategy + Composite* for swappable backends; *YAGNI* (plain function) when only one fixed path exists.
5. **End-to-End Dynamic Trace**: Walk **1 happy path** and **1 failure/edge path** step-by-step (`Input -> Step 1 -> Step 2 -> Cleanup -> Output/Error`).
6. **Python Design Notes (Learning Takeaways)**: In 3–5 bullets, explain *why* the chosen Python idioms/patterns beat naive alternatives and which subtle pitfalls were avoided (e.g., closure late-binding, mutable defaults, blocking the event loop, GC-dropped tasks).
7. **Tasks & Executable Acceptance Criteria**: Break work into atomic, testable steps; define **Given / When / Then** scenarios (happy + failure cases) and exact verification commands with expected outputs (no vague claims).

### Python Style & Engineering Rules (Standard Library First)
- Use Python 3.12+ standard library primitives: `typing.Protocol` (prefer over `abc.ABC`, max 2 inheritance levels), `collections.abc` (`Sequence`/`Mapping` in, concrete types out), `@dataclass(frozen=True, slots=True)` with `__post_init__` boundary validation, `TypedDict`, `NamedTuple`, `StrEnum`, `contextlib` (`@contextmanager`/`@asynccontextmanager` with `try...yield...finally`), `AsyncIterator` for streams, `pathlib.Path`, `match/case`, `functools.partial`/`wraps`.
- **Forbidden**: unrequested third-party dependencies, custom metaclasses, `__getattr__` proxies, hidden import-time side effects, silent `except` swallowing (always chain with `raise ... from err`), and unbounded loops.
- **Quality Bar**: Keep modules focused (~250 lines max when practical), write "Why"-focused docstrings, cover happy + error paths with fast offline unit tests (`Protocol` fakes/stubs), and pass the project's configured lint, strict type-check, and test commands.
