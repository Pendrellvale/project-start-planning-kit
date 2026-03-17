# Prompt: Generate System Design

## Use Case

Use this when you already have a project concept and rough structure, and want AI to define the system at implementation-ready level.

## Prompt Template

```md
Act as a senior software architect.

Based on the project description below, generate a practical system design that is detailed enough to support implementation, but does not overengineer for uncertain future needs.

Please include:
- main modules and their responsibilities
- system boundaries
- likely data flow
- external integrations
- auth and permission needs
- performance and reliability expectations
- security considerations
- architectural constraints
- open questions that still matter

Also identify:
- what should be kept simple in v1
- what can safely evolve later
- what parts are most likely to cause structural refactors if ignored now

Output format:
1. System summary
2. Module design
3. Data flow
4. Non-functional concerns
5. Simplicity vs future evolution
6. Open questions

Project description:
[paste description here]
```
