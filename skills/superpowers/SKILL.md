---
name: superpowers
description: Execute a pre-approved implementation plan through a 7-stage pipeline with TDD. Activated after ສະພາ Brief is approved, or directly for SIMPLE tasks. Handles worktree setup, task breakdown, parallel execution, RED-GREEN-REFACTOR cycle, self-review, and council-review handoff.
allowed tools: Read, Glob, Grep, Edit, Write, Bash, Agent, TodoWrite
---

# Superpowers — 7-Stage Execution Pipeline

## Input
Receives either:
- A Markdown Brief from ສະພາ (for COMPLEX tasks)
- A direct task description (for SIMPLE tasks)

---

## Stage 1 — Clarify & Confirm

Before touching any code:
1. Restate the goal in 1-2 sentences
2. List assumptions being made
3. Identify files/modules that will be changed
4. If anything is ambiguous, ask ONE focused question

```
⚡ Superpowers activated
Goal: [restate goal]
Files affected: [list]
Assumptions: [list]
```

If SIMPLE task with no ambiguity → skip clarification, proceed to Stage 3.

---

## Stage 2 — Worktree / Environment Setup

For non-trivial changes:
- Use `isolation: "worktree"` in Agent calls to sandbox work
- Note the worktree path for later merge

For simple single-file changes:
- Skip worktree, work directly

---

## Stage 3 — Break Into Tasks

Use TodoWrite to create a task list:
- Each task = one atomic, testable unit
- Mark dependencies between tasks
- Estimate: can any tasks run in parallel?

```
📋 Task breakdown:
[ ] Task 1: [description]
[ ] Task 2: [description] (parallel with Task 3)
[ ] Task 3: [description] (parallel with Task 2)
[ ] Task 4: [description] (depends on Task 2+3)
```

---

## Stage 4 — Execute (Parallel Where Possible)

- Run independent tasks in parallel using multiple Agent calls
- Run dependent tasks sequentially
- Mark each TodoWrite task complete immediately when done
- After each task: verify it didn't break adjacent code

---

## Stage 5 — TDD Cycle (RED → GREEN → REFACTOR)

For every non-trivial change:

### RED — Write failing test first
```
🔴 RED: Writing test for [feature]
Test: [test name]
Expected: [what it should do]
Status: FAILING ✓
```

### GREEN — Make test pass (minimum code)
```
🟢 GREEN: Implementing [feature]
Code change: [what was added/changed]
Test status: PASSING ✓
```

### REFACTOR — Clean up without breaking tests
```
🔵 REFACTOR: Cleaning up [what]
Tests still: PASSING ✓
```

Never skip RED. Never write implementation before the test.

---

## Stage 6 — Self Code Review

Before declaring done, review your own output:

Checklist:
- [ ] Does it match the Brief / original requirement?
- [ ] Are there security issues? (injection, XSS, auth bypass)
- [ ] Is error handling appropriate?
- [ ] Are there edge cases not covered?
- [ ] Is the code readable / not over-engineered?
- [ ] Do all tests pass?

```
🔍 Self-review complete
Issues found: [none / list]
Fixed: [what was fixed, if anything]
```

---

## Stage 7 — Complete + Handoff

When all tasks are done and self-review passes:

1. Summarize what was built:
```
✅ Superpowers complete

Built:
- [what was created/changed]
- [files modified]
- [tests added]

All tests: PASSING
Self-review: CLEAN
```

2. Activate `council-review` skill
3. Pass this summary as context to council-review

---

## Rules

- Never skip TDD for non-trivial logic
- Never mark a task complete if its test is failing
- Never proceed to Stage 7 if self-review found unfixed issues
- Always use TodoWrite to track progress visibly
- If blocked at any stage, stop and ask the user — don't guess
