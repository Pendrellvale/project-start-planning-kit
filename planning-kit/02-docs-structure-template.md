# Project Docs Structure Template

## Purpose

Use this document to initialize a documentation system for a software project that will be built with ongoing AI collaboration. The goal is not to create heavy process. The goal is to give both humans and agents a stable place for project truth, decisions, and change history.

## Why This Matters

Without a clear docs structure, projects often run into the same problems:

- requirements live only in chat history
- architecture decisions are forgotten
- code changes happen without updating docs
- new AI sessions need the whole project re-explained
- feature ideas get mixed with current scope

This template is designed to prevent those common failures.

## Recommended Folder Layout

```text
docs/
|- 00-overview.md
|- 01-requirements.md
|- 02-architecture.md
|- 03-data-model.md
|- 04-api.md
|- 05-ui-flow.md
|- 06-dev-rules.md
|- 07-testing.md
|- 08-deployment.md
|- changelog.md
`- decisions/
   |- 001-tech-stack.md
   |- 002-folder-structure.md
   `- 003-key-tradeoffs.md
```

## What Each File Should Contain

### `00-overview.md`

Use this for the stable project summary:

- one-sentence description
- target users
- problem statement
- project value
- current phase
- in-scope work
- out-of-scope work

### `01-requirements.md`

Use this for feature requirements:

- must-have features
- should-have features
- later-phase ideas
- acceptance criteria
- business or user rules

### `02-architecture.md`

Use this for system structure:

- main modules
- module responsibilities
- data flow
- integration points
- architectural constraints
- approved boundaries between layers

### `03-data-model.md`

Use this for data design:

- entities
- fields
- relationships
- validation rules
- derived values
- storage decisions
- migration notes if relevant

### `04-api.md`

Use this for interfaces:

- API endpoints or internal service contracts
- request format
- response format
- error handling rules
- auth expectations
- versioning notes if needed

### `05-ui-flow.md`

Use this for user-facing flow:

- pages or screens
- navigation
- user journeys
- form behavior
- loading, empty, and error states
- permissions or role-based differences if any

### `06-dev-rules.md`

Use this for working agreements:

- coding rules
- naming rules
- directory rules
- testing requirements
- documentation update requirements
- change escalation rules
- dependency rules

### `07-testing.md`

Use this for testing expectations:

- test strategy
- critical flows that must be covered
- what is manually tested
- what is automated
- known testing gaps
- how to verify a release

### `08-deployment.md`

Use this for delivery and runtime notes:

- environments
- deployment steps
- environment variables
- build commands
- rollback notes
- known operational risks

### `changelog.md`

Use this for implementation history:

- dated entries
- features added
- bugs fixed
- behavior changes
- notable refactors

### `decisions/*.md`

Use this for short decision records when structure, tooling, or long-term maintenance choices matter.

Recommended format:

```md
# Decision: [Title]

## Status
Accepted / Proposed / Superseded

## Context

## Options Considered

## Decision

## Consequences
```

## Recommended Initialization Content

When starting a project, each file should have at least:

- a one-line purpose
- headings
- placeholder content
- a "last updated" date if you want stronger discipline

That is enough for AI to start working with structure.

## Example Starter For `00-overview.md`

```md
# Project Overview

## Summary

## Target Users

## Problem Statement

## Current Phase

## In Scope

## Out Of Scope
```

## Example Starter For `01-requirements.md`

```md
# Requirements

## Must Have

## Should Have

## Later

## Acceptance Criteria
```

## Recommended Working Rules

- Keep each document focused on one concern
- Do not mix backlog items into architecture docs
- Do not use docs as a dumping ground for random notes
- Update docs during implementation, not long after
- Prefer short, testable statements over vague prose
- Add a decision record when a change affects structure or maintenance

## Common Pitfalls To Avoid

### Pitfall 1: Writing Docs That Are Too Abstract

Bad:

> The system should be scalable and user-friendly.

Better:

> The user can save a timesheet entry and see the updated weekly total immediately.

### Pitfall 2: Keeping Critical Scope Only In Chat

If something matters for the project, move it into docs. Chat history is not a reliable source of truth.

### Pitfall 3: Letting Docs Drift From Code

If code changes but docs do not, future AI sessions will confidently act on stale information. That creates expensive mistakes.

### Pitfall 4: Mixing Future Ideas With Current Commitments

Keep future ideas in backlog or a later section. Do not let them silently shape current architecture unless you have chosen that on purpose.

### Pitfall 5: Skipping Testing And Deployment Notes

Many beginner projects document features but not how to verify or ship them. That creates confusion later, especially during demos or handoffs.

## When To Update Which File

- Update `00-overview.md` when project scope or phase changes
- Update `01-requirements.md` when feature commitments change
- Update `02-architecture.md` when module boundaries change
- Update `03-data-model.md` when fields or relationships change
- Update `04-api.md` when interfaces change
- Update `05-ui-flow.md` when user journeys change
- Update `07-testing.md` when verification strategy changes
- Update `08-deployment.md` when runtime or deployment steps change
- Update `changelog.md` whenever meaningful work is completed

## Why This Structure Helps AI

This layout gives the agent:

- a stable project overview
- a clear place to read requirements
- a dedicated source for constraints
- a history of technical decisions
- a place to verify testing and delivery expectations

That reduces repeated explanation and improves continuity across sessions.
