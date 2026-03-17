# AI Project Brief Template

## Purpose

Use this brief at the start of a project or before a major phase. It gives an AI agent enough context to work efficiently without needing repeated explanation in every session.

## Why This Matters

A brief reduces common collaboration problems:

- the AI solves the wrong problem
- the AI assumes the wrong scope
- the AI proposes architecture that does not match your phase
- important constraints are forgotten
- sessions become inconsistent over time

## Full Template

```md
# Project Brief

## 1. Project Name
[Project name]

## 2. One-Sentence Summary
[What the project does in one sentence]

## 3. Problem It Solves
[Describe the user or business problem]

## 4. Target Users
- [user type]
- [user type]

## 5. Current Stage
[idea / prototype / MVP / production / refactor]

## 6. In Scope Now
- [feature]
- [feature]
- [feature]

## 7. Out Of Scope Now
- [feature]
- [feature]

## 8. Success Criteria For This Phase
- [what must be true for this phase to count as successful]
- [what must be working]

## 9. Tech Stack
- Frontend:
- Backend:
- Database:
- Hosting:
- Testing:

## 10. Key Constraints
- [time constraint]
- [budget constraint]
- [technical constraint]
- [compatibility constraint]

## 11. Known Risks
- [risk]
- [risk]

## 12. Directory Expectations
- `src/` for app code
- `tests/` for tests
- `docs/` for project docs
- `tasks/` for work tracking

## 13. Coding Preferences
- [style preference]
- [dependency preference]
- [naming preference]

## 14. Documentation Requirements
For each meaningful task, produce:
- implementation summary
- modified files list
- test notes
- changelog entry

## 15. Testing Expectations
- [what must be tested]
- [manual or automated expectations]

## 16. Architecture Change Policy
[State whether the AI can change structure freely, must propose first, or must not change it]

## 17. Definition Of Done
A task is done when:
- code is implemented
- tests are updated or justified
- relevant docs are updated
- summary is provided

## 18. Immediate Next Task
[Describe the next task for the AI]
```

## Short Prompt Version

If you want a smaller version for quick sessions, use this:

```md
Project: [name]
Goal: [main goal]
Current stage: [stage]
Current task: [task]
Stack: [stack]
Constraints: [constraints]
Known risks: [risks]
Do not change: [protected structure or modules]
Always update: [docs or records]
Output required: [summary / tests / docs / changelog]
```

## Recommended Usage

Use the full template:

- when starting a new repo
- before handing work to a new agent
- before a major feature phase
- before a refactor phase

Use the short prompt:

- for day-to-day feature implementation
- for bug fixes
- for follow-up sessions on an already structured project

## Common Pitfalls To Avoid

### Pitfall 1: Briefs That Only Describe Features

Also include phase, constraints, risks, and what not to change.

### Pitfall 2: Leaving Out What Success Means

If success criteria are missing, the AI may optimize for the wrong thing.

### Pitfall 3: Omitting Risks

If you already know the project is likely to change in certain areas, say so early.

### Pitfall 4: Not Updating The Brief

If the project phase changes but the brief does not, future sessions will keep making outdated assumptions.

## Best Practice

Keep this brief versioned in the repo. Update it when:

- scope changes
- stack changes
- major constraints change
- delivery expectations change
- risk profile changes

That way the AI always has a reliable source of truth.
