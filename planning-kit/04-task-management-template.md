# Task Management Template For AI Collaboration

## Purpose

Use this template to manage active work in a way that keeps AI sessions focused, prevents random priority switching, and leaves a usable development record behind.

## Why This Matters

Without task management, AI work often becomes:

- too broad
- hard to verify
- mixed with unrelated ideas
- difficult to hand off
- difficult to summarize later

This template helps keep one session aligned with one clear objective.

## Suggested Folder

```text
tasks/
|- backlog.md
|- in-progress.md
`- done.md
```

## `backlog.md` Template

```md
# Backlog

## High Priority

### TASK-001 - [Task Title]
- Goal:
- Why it matters:
- Scope:
- Acceptance criteria:
- Dependencies:
- Docs update required: yes/no
- Notes:

## Medium Priority

### TASK-002 - [Task Title]
- Goal:
- Why it matters:
- Scope:
- Acceptance criteria:
- Dependencies:
- Docs update required: yes/no
- Notes:

## Low Priority
```

## `in-progress.md` Template

```md
# In Progress

## Active Task

### TASK-XXX - [Task Title]
- Owner: AI / Human / Shared
- Started:
- Goal:
- Current status:
- Scope boundary:
- Files likely affected:
- Risks:
- Blockers:
- Docs to update:
- Next action:
```

## `done.md` Template

```md
# Done

### TASK-XXX - [Task Title]
- Completed on:
- Summary:
- Files changed:
- Tests:
- Docs updated:
- Notes:
```

## How To Use This With AI

When assigning a task to the AI:

1. Write or refine the task in `backlog.md`
2. Move the selected task to `in-progress.md`
3. Add goal, acceptance criteria, and likely affected files
4. Ask the AI to work only on that task
5. When finished, move the result to `done.md`

This keeps the session narrow and reduces context drift.

## Good Task Writing Rules

Write tasks so they are:

- small enough to finish in one focused session
- specific enough to verify
- limited in scope
- connected to a clear outcome
- independent from unrelated cleanup

Bad example:

> Improve the whole app.

Good example:

> Add weekly summary calculations to the timesheet page and display total hours for the selected week.

## Task Size Guidance

Try to keep a single AI task within one of these buckets:

- one feature
- one bug fix
- one refactor
- one test expansion
- one documentation update

If a task touches too many unrelated areas, split it first.

## Recommended Extra Fields

If your project is more complex, add:

- screenshots needed
- API change required: yes/no
- data migration required: yes/no
- rollback concern: yes/no
- release note required: yes/no

## Common Pitfalls To Avoid

### Pitfall 1: Tasks That Are Too Big

If a task includes feature work, cleanup, refactor, and docs all at once, completion becomes vague and quality drops.

### Pitfall 2: No Acceptance Criteria

If you cannot tell whether the task is done, the AI cannot reliably stop at the right point either.

### Pitfall 3: Mixing New Ideas Into Active Work

Capture new ideas in backlog first. Do not constantly expand the in-progress task.

### Pitfall 4: Forgetting Docs And Testing Work

If the task changes behavior, include doc updates and testing expectations in the task itself.

### Pitfall 5: No Record Of What Was Finished

If the done list is empty or vague, you lose development history that would later help with reports, demos, and handoffs.

## Suggested Priority Rule

If multiple tasks compete, prefer this order:

1. tasks that unblock other work
2. tasks required for a usable MVP
3. tasks that reduce high risk
4. polish or convenience work

## Why This Saves Time

A simple task system gives:

- better focus
- easier handoff
- clearer records
- less repeated explanation
- easier reporting later
