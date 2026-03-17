# Prompt: Generate Feature Breakdown

## Use Case

Use this when you want AI to break a project or phase into concrete features and implementation tasks.

## Prompt Template

```md
Act as a senior product engineer and project planner.

Based on the project context below, break the work into practical features and implementation tasks for a solo developer.

Please:
- group work by user-facing outcome
- separate MVP tasks from later tasks
- keep tasks small enough for focused AI implementation sessions
- identify dependencies between tasks
- flag tasks that are risky or likely to affect architecture
- suggest acceptance criteria for each major task

Output format:
1. MVP feature list
2. Later feature list
3. Task breakdown
4. Dependency notes
5. Risky tasks
6. Suggested implementation order

Project context:
[paste context here]
```
