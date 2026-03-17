# AI Software Project Planning Guide

## Purpose

This document is a reusable guide for planning a software project before handing major implementation work to an AI agent. The goal is not to design everything perfectly in advance. The goal is to create a stable enough foundation so the AI can work efficiently, produce useful artifacts, and avoid expensive structural rework.

## Core Principle

Separate the project into two categories early:

- Things that should stay stable
- Things that are expected to evolve

Stable items should be documented clearly and changed carefully. Evolving items should be tracked in a structured way so the project can grow without losing consistency.

## What To Plan First

Before writing much code, define these five items.

### 1. Project Goal Document

Write down:

- what the software is for
- who the users are
- what problem it solves
- what is out of scope for now

This prevents the AI from drifting into unrelated features.

### 2. Requirements List

Split requirements into:

- must have
- should have
- later / optional

Each requirement should be short and testable. Example:

> The user can create a work log entry and filter records by date.

### 3. Technical Decisions

Decide these up front:

- frontend stack
- backend stack
- database
- authentication approach
- deployment target
- testing approach
- documentation format

AI works best when the tech stack is stable. Mid-project stack changes create large amounts of waste.

### 4. Project Structure

Define:

- folder layout
- module boundaries
- naming conventions
- where shared types live
- where tests live
- where docs live

This gives the AI a clear map and reduces structural thrashing.

### 5. Collaboration Rules For Agents

Create rules for how the AI should work in the repo:

- which files must be read before coding
- when architecture changes require approval
- whether docs must be updated with each feature
- what output each task must produce
- what the AI must never change without permission

This becomes the operating system for future AI sessions.

## A Structure That Works Well With AI

Recommended project layout:

```text
project/
├─ docs/
│  ├─ 00-overview.md
│  ├─ 01-requirements.md
│  ├─ 02-architecture.md
│  ├─ 03-data-model.md
│  ├─ 04-api.md
│  ├─ 05-ui-flow.md
│  ├─ 06-dev-rules.md
│  ├─ changelog.md
│  └─ decisions/
│     ├─ 001-tech-stack.md
│     ├─ 002-auth-strategy.md
│     └─ 003-folder-structure.md
├─ tasks/
│  ├─ backlog.md
│  ├─ in-progress.md
│  └─ done.md
├─ prompts/
│  ├─ build-feature.md
│  ├─ refactor-module.md
│  ├─ write-tests.md
│  └─ generate-docs.md
├─ src/
├─ tests/
├─ scripts/
├─ AGENTS.md
└─ README.md
```

## How To Avoid Mid-Project Structural Rework

Structural rework usually comes from unclear boundaries, not from poor coding speed. Use these rules.

### Freeze The Core Directory Layout Early

Choose the main folders once and treat them as stable. Add files freely, but avoid moving the whole architecture unless there is a strong reason.

### Record Architecture Changes Before Implementing Them

When a structural change is needed, create a short decision note first:

- why the change is needed
- what will change
- what modules are affected
- what happens if you do not change it

This prevents random refactors driven by the current conversation only.

### Put New Ideas Into Backlog First

Do not interrupt active implementation every time a new idea appears. Capture it in a backlog document, then prioritize it later.

### Update Docs During Delivery, Not At The End

For each completed feature, update:

- requirements
- API or data model if needed
- changelog
- known limitations

This keeps AI context fresh and reduces onboarding cost in future sessions.

## The Best Workflow For AI Agents

A good default workflow is:

1. Read overview, requirements, and dev rules
2. Confirm the task objective
3. Check whether the task affects architecture
4. If architecture is affected, propose the change before coding
5. Implement the code
6. Add or update tests
7. Update docs
8. Record the change in changelog

This is much more efficient than asking the AI to "just build it."

## Define Extra Outputs In Advance

If you want the AI to also generate project records and reusable documentation, define the required outputs now.

For each completed task, ask for:

- feature summary
- implementation summary
- list of modified files
- test notes
- known limitations
- next-step suggestions

Suggested template:

```md
## Task
## What Was Implemented
## Files Changed
## API / Data Changes
## Test Notes
## Risks And Limitations
## Next Steps
```

## The Highest-Leverage File

If you only prepare one file before starting AI-driven development, make it a project rules file. It can be named `PROJECT_RULES.md` or added to `AGENTS.md`.

It should include:

- project goal
- current scope
- tech stack
- folder structure
- naming rules
- documentation rules
- prohibited actions
- architecture change rules
- required deliverables after each task

This gives the AI a stable operational contract across sessions.

## Final Guideline

Do not aim for a design that never changes. Aim for:

- a stable high-level structure
- flexible internal evolution
- documented decisions
- fast re-entry for every new AI session

That is the real time-saving strategy.
