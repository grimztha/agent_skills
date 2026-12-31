# Definition of Done (DoD)

The project-wide quality bar that applies to **every** change across any coding agent harness, complementing task-specific acceptance criteria. A task is not complete until both its acceptance criteria ("did we build the right thing?") and this Definition of Done ("did we build it right?") are satisfied with concrete evidence.

## 1. Correctness & Behavior Verification
- [ ] All acceptance criteria for the task or slice are met.
- [ ] Behavior is verified at runtime (not just "compiles" or "looks right by inspection").
- [ ] Edge cases (empty inputs, nulls, boundary values, timeouts, error paths, concurrent access) are handled explicitly.
- [ ] No silent failures or swallowed exceptions.

## 2. Automated Tests & Quality Gates
- [ ] New behavior or bug fixes are covered by automated tests that fail without the change and pass with it.
- [ ] Existing test suite passes with zero regressions (run via the repository's native test runner).
- [ ] Type-checking (`tsc --noEmit`, `pyright`, `mypy`, `cargo check`, etc.) and linting/formatting pass cleanly.
- [ ] Build succeeds without new warnings or errors.

## 3. Scope, Simplicity & Architecture
- [ ] Diff is minimal and surgical — no drive-by refactors, unrelated formatting churn, or unrequested features.
- [ ] Existing project conventions (found in `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or neighboring modules) are respected.
- [ ] No dead code, debug logs, commented-out blocks, or temporary scaffolding left behind.
- [ ] Existing comments and docstrings that explain *why* are preserved accurately.

## 4. Security, Performance & Observability
- [ ] No hardcoded secrets, API keys, tokens, or `.env` values in code or commits.
- [ ] All external inputs (user input, webhooks, files, LLM outputs) are validated at system boundaries.
- [ ] No obvious performance anti-patterns introduced (N+1 queries, unbounded loops/lists, blocking I/O on hot paths).
- [ ] Structured logs, metrics, or error context are included where operational visibility is needed.

## 5. Documentation & Handoff
- [ ] Public APIs, CLI flags, configuration changes, or database migrations are documented.
- [ ] Non-obvious architectural trade-offs or constraints are recorded (inline *why* comments or ADRs).
- [ ] Verification evidence (exact commands run and observed outputs) is summarized clearly for the reviewer.
