---
name: git-workflow
description: Comprehensive git discipline for AI agents and developers. Use when making commits, managing branches, following commit conventions, auditing for secrets and PII before pushing, or establishing version control workflows for any project.
---

# Git Workflow

Comprehensive git discipline for AI agents and developers. Covers branching, commit strategy, message conventions, secret hygiene, and push safety. Works with any project, any language, any git host.

---

## Overview

Treat git as your safety net, documentation, and collaboration layer. With AI agents generating code at high speed, disciplined version control keeps changes manageable, reviewable, and reversible.

**Core mindset:** Commits are save points. Branches are sandboxes. History is documentation.

---

## Branching Strategy

### Trunk-Based Development (Recommended)

Keep `main` always deployable. Work in short-lived feature branches that merge back within 1-3 days.

```
main ──●──●──●──●──●──●──●──  (always deployable)
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← short-lived feature branches
```

- **Long-lived branches are costs.** Every day a branch lives, it accumulates merge risk.
- **Release branches are acceptable** when stabilizing a release while main moves forward.
- **Feature flags > long branches.** Prefer deploying incomplete work behind flags.

### Branch Naming

```
feature/short-description   → feature/task-creation
fix/short-description       → fix/duplicate-tasks
chore/short-description     → chore/update-deps
refactor/short-description  → refactor/auth-module
```

### Parallel Work with Worktrees

For multiple AI agents or parallel feature work:

```bash
# Create separate working directories for each branch
git worktree add ../project-feature-a feature/task-creation
git worktree add ../project-feature-b feature/user-settings

# Each directory has its own branch; agents don't interfere
# Clean up when done
git worktree remove ../project-feature-a
```

---

## Commit Discipline

### Commit Early, Often, and Small

The golden rule of git: **commit early, commit often, and keep commits small.** Each successful increment gets its own verified commit — never accumulate large uncommitted changes that block review, debugging, or reversion.

```
Work pattern:
  Implement slice → Test → Verify → Commit → Next slice

Not this:
  Implement everything → Hope it works → Giant commit
```

**Why early and often?**
- Each commit is a save point. If the next change breaks something, you can revert to the last known-good state instantly.
- Small, verified commits make reviews trivial and reverts safe.
- Frequent commits create a clear history that documents *how* the feature evolved, not just the end result.

### Atomic Commits

Small doesn't mean fragmented. Each commit must be **atomic and cohesive** — one complete, logical change that makes sense on its own:

- **One logical thing per commit.** Don't mix refactoring with feature work, or formatting with behavior changes.
- **Commit when verified,** not when code is written. Tests should pass before you commit.
- **Avoid micro-commits** for trivial tweaks ("wip", "fixed typo", "trying again") that break atomicity.
- **Avoid giant commits** that bundle multiple features or days of work.

**Atomic + small is the sweet spot:** each commit is small enough to review quickly, but complete enough to stand alone as a verified increment.

### Size Guidelines

```
~100 lines   → Easy to review, easy to revert
~300 lines   → Acceptable for a single logical change
~1000 lines  → Split into smaller changes
```

### The Save Point Pattern

```
Agent starts work
    │
    ├── Makes a change
    │   ├── Test passes? → Commit → Continue
    │   └── Test fails? → Investigate → Fix or ask to revert
    │
    └── Feature complete → Clean history of verified increments
```

If something goes wrong, inspect `git diff` first. `git reset --hard HEAD` discards all uncommitted changes to tracked files, so get explicit approval before running it.

---

## Commit Messages

### Format

```
<type>: <short imperative summary>

<optional body explaining why, not what>
```

### Type Prefixes

| Prefix     | Use Case |
|------------|----------|
| `feat`     | New features, capabilities, major enhancements |
| `fix`      | Bug fixes, error handling, regression patches |
| `add`      | Adding new files, routes, assets, standalone modules |
| `remove`   | Removing dead code, obsolete files, unused elements |
| `refactor` | Code restructuring that changes neither behavior nor features |
| `chore`    | Maintenance, dependency updates, config, build tweaks |
| `docs`     | Documentation additions or updates |
| `test`     | Adding, updating, or fixing tests |

### Good vs Bad Messages

```
# Good: Explains intent and context
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses schema validation at the route handler level.

# Bad: Describes what's obvious from the diff
update auth.ts

# Bad: Too vague
fix bug
```

**Key principle:** Messages explain the *why*, not just the *what*. Future developers and agents will read history to understand changes.

---

## Pre-Commit Hygiene

### 1. Inspect Staged Changes

```bash
git status --short
git diff --staged
```

Verify you're committing the right files with the right changes.

### 2. Secret & PII Audit

**Never commit sensitive data.** Check for:

**Credentials & Secrets:**
- API keys and tokens (OpenAI, Anthropic, Google, AWS, GitHub PATs, Slack, JWTs)
- Private keys and certificates (`-----BEGIN PRIVATE KEY-----`, `.pem`, `.key`, `id_rsa`)
- Database connection strings with embedded passwords
- Environment files (`.env`, `.env.local`, `secrets.json`, `credentials.json`)

**Personally Identifiable Information:**
- Hardcoded local file paths (`C:\Users\username\...`, `/home/username/...`)
- Personal emails, phone numbers, home addresses
- Internal network identifiers (private IPs, internal hostnames)

**Quick check:**
```bash
# Lists matching file names only, so secret values aren't printed
git diff --staged --name-only -i -G'password|secret|api_key|token|sk-|AKIA|-----BEGIN'
```

**Remediation if found:**
1. Unstage: `git restore --staged <file>`
2. Replace with environment variables or placeholders
3. Add file patterns to `.gitignore`
4. If already committed locally: ask for explicit approval, then `git reset --soft HEAD~1` to rewrite history

### 3. Run Quality Checks

```bash
# Run tests
npm test  # or equivalent

# Run linter
npm run lint  # or equivalent

# Run type checking
npx tsc --noEmit  # or equivalent
```

### 4. Check .gitignore

Standard exclusions for most projects:
```
node_modules/
dist/
build/
.env
.env.local
.scratch/
*.pem
*.key
id_rsa
coverage/
.DS_Store
```

---

## Remote Push Safety

The Golden Rules in `AGENTS.md` govern every push, including diff approval and separate approval for force and tag pushes.

- **Never push automatically.** Local commits are safe; remote pushes affect others.
- **Push only on explicit request** or when the user specifically asks for it.
- **Each push request is one-time.** Don't treat a previous push request as standing permission.
- **Secret audit must pass before pushing.** Never push code containing credentials or PII.

---

## Change Summaries

After making modifications, provide a structured summary:

```
CHANGES MADE:
- src/routes/tasks.ts: Added validation middleware to POST endpoint
- src/lib/validation.ts: Added TaskCreateSchema using Zod

INTENTIONALLY NOT TOUCHED:
- src/routes/auth.ts: Similar validation gap, but out of scope
- src/middleware/error.ts: Could improve error format (separate task)

POTENTIAL CONCERNS:
- Zod schema is strict — rejects extra fields. Confirm this is desired.
- Added zod dependency (72KB gzipped).
```

This documents scope discipline and surfaces unintended changes for review.

---

## Using Git for Debugging

```bash
# Find which commit introduced a bug
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git checkouts midpoints; run tests to narrow down

# View recent changes
git log --oneline -20
git diff HEAD~5..HEAD -- src/

# Find who last changed a specific line
git blame src/services/task.ts

# Search commit messages
git log --grep="validation" --oneline
```

---

## Common Rationalizations (and Why They're Wrong)

| Rationalization | Reality |
|-----------------|---------|
| "I'll commit when the feature is done" | One giant commit is impossible to review, debug, or revert. |
| "The commit message doesn't matter" | Messages are documentation for future developers and agents. |
| "I'll squash everything later" | Squashing destroys the development narrative. Prefer clean commits from the start. |
| "Branches add overhead" | Short-lived branches are free and prevent conflicting work from colliding. |
| "I don't need a .gitignore" | Until `.env` with production secrets gets committed. |

---

## Verification Checklist

Before every commit:

- [ ] Commit does one logical thing
- [ ] Tests pass
- [ ] Linting passes (no new warnings)
- [ ] Type checking passes (if applicable)
- [ ] No secrets or PII in the diff
- [ ] No formatting-only changes mixed with behavior changes
- [ ] Commit message follows conventions and explains why
- [ ] `.gitignore` covers standard exclusions

Before pushing:

- [ ] Secret audit passed
- [ ] User explicitly requested the push
- [ ] All commits are clean and verified

---

## Limitations

- This skill provides git discipline guidelines; it does not replace project-specific conventions. Check the repository for existing branching strategies, commit message formats, or CI requirements.
- Some projects use different workflows (gitflow, release branches) — adapt the principles to fit.
- Secret detection via grep is a heuristic; it catches common patterns but not all sensitive data. Manual review is always required.
