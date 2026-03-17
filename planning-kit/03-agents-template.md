# AGENTS.md Template For AI-Driven Projects

Use this as a starting point for a project-level `AGENTS.md`. It is designed for common real-world cases where the project owner wants AI help without losing control of scope, structure, or documentation quality.

```md
# AGENTS.md

## Project Goal

This project exists to:

- [describe the product goal]
- [describe the target users]
- [describe the key business or user outcome]

## Current Phase

[idea / prototype / MVP / production / refactor]

## Current Scope

In scope:

- [feature or area]
- [feature or area]

Out of scope for now:

- [feature or area]
- [feature or area]

## Required Read Order Before Coding

Before making changes, always read:

1. `README.md`
2. `docs/00-overview.md`
3. `docs/01-requirements.md`
4. `docs/06-dev-rules.md`
5. `tasks/in-progress.md` if it exists
6. Any directly relevant module files

## Tech Stack

- Frontend: [stack]
- Backend: [stack]
- Database: [database]
- Testing: [test framework]
- Deployment: [target]

Do not change the tech stack without explicit approval.

## Directory Rules

- `src/` contains implementation code
- `tests/` contains tests only
- `docs/` contains project documentation
- `scripts/` contains automation scripts
- `prompts/` contains reusable AI instruction templates
- `tasks/` contains current work tracking

Do not reorganize the top-level structure without approval.

## Coding Rules

- Follow existing code style and naming conventions
- Prefer small, focused changes
- Do not introduce new dependencies unless necessary
- Add comments only when logic is not obvious
- Avoid broad refactors unless the task requires them
- Do not rewrite working code only for style preference
- Prefer the simplest solution that satisfies the current scope

## Documentation Rules

For any meaningful feature or structural change, update relevant docs:

- `docs/01-requirements.md` if scope changes
- `docs/02-architecture.md` if module structure changes
- `docs/03-data-model.md` if data structures change
- `docs/04-api.md` if interfaces change
- `docs/05-ui-flow.md` if user behavior changes
- `docs/07-testing.md` if verification strategy changes
- `docs/changelog.md` for completed work

## Testing Rules

- Add or update tests when practical and proportionate
- If tests are not added, explain why
- Manually verify critical user flows when automated coverage is absent
- Do not claim something is verified unless it was actually checked

## Architecture Change Rule

If a task changes project structure, shared interfaces, storage strategy, or system boundaries:

1. Pause implementation
2. Propose the change
3. Explain impacted areas
4. Explain tradeoffs
5. Wait for confirmation if the impact is significant

## Dependency Rule

Before adding a dependency, check:

1. whether the existing stack already solves the problem
2. whether the dependency will increase maintenance cost
3. whether the same result can be achieved with simpler code

If a new dependency is added, explain why it is worth it.

## Task Completion Output

After completing a task, provide:

- what was implemented
- files changed
- tests run or not run
- documentation updated
- known limitations
- suggested next step

## Prohibited Actions Without Approval

- changing top-level project structure
- switching frameworks
- deleting major modules
- changing data storage strategy
- introducing complex infrastructure
- performing large speculative refactors

## Preferred Delivery Workflow

1. Read context
2. Confirm the active task
3. Check whether structure is affected
4. Implement
5. Test
6. Update docs
7. Summarize outcome

## If Requirements Are Unclear

- make the smallest safe assumption
- state the assumption clearly
- avoid widening scope
- prefer asking for confirmation only when the risk is structural or expensive

## Definition Of Done

A task is done when:

- code is implemented
- tests are updated or the gap is explained
- relevant docs are updated
- the result is summarized clearly
```

## Notes For Customization

Customize these sections first:

- Project Goal
- Current Phase
- Current Scope
- Tech Stack
- Directory Rules
- Prohibited Actions

If the project is small, keep this file short. If the project has multiple agents, many handoffs, or architecture risk, make this file stricter.

## Recommended Extra Rule

Add this if you want stronger control over AI behavior:

```md
For new feature work, do not create new architectural layers unless there is a documented need in `docs/decisions/`.
```

This single rule often prevents unnecessary overengineering.
