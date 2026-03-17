# Planning Kit

This folder contains reusable Markdown templates for planning and running AI-assisted software projects.

## Who This Is For

This kit is especially useful if you:

- are new to project development
- want AI or agents to help across multiple sessions
- want to reduce structural rework
- want code, docs, and records to evolve together
- want reusable material for reports, demos, or handoff later
- are working like a solo developer but want small-company-level project discipline

## What Is Included

### Core Planning

#### `01-ai-project-planning-guide.md`
Use this first to understand how to structure the project, freeze important decisions early, and collaborate effectively with AI.

#### `02-docs-structure-template.md`
Use this to create a stable `docs/` system.

#### `03-agents-template.md`
Use this to define project rules for agents.

#### `04-task-management-template.md`
Use this to keep implementation work focused and traceable.

#### `05-ai-project-brief-template.md`
Use this to hand context to AI before each project phase or work session.

### Idea To Project Templates

#### `06-idea-intake-and-feasibility-template.md`
Use this when you only have an idea and want AI to evaluate scope, difficulty, risks, and project shape.

#### `07-project-bootstrap-request-template.md`
Use this when you want AI to turn a validated idea into an initial repo structure and planning setup.

#### `14-master-project-kickoff-template.md`
Use this as the single all-in-one launcher when you want one document to guide AI from idea to project bootstrap.

### Design Templates

#### `08-system-design-template.md`
Use this to define modules, boundaries, integrations, and non-functional needs.

#### `09-feature-spec-template.md`
Use this before building any important feature.

#### `10-data-and-api-planning-template.md`
Use this when the app needs explicit entity, storage, and interface planning.

### Delivery Templates

#### `11-roadmap-and-milestone-template.md`
Use this to split a larger project into realistic phases.

#### `12-testing-release-and-operations-template.md`
Use this to define how the product will be verified, released, and maintained.

#### `13-agent-task-packet-template.md`
Use this to hand one precise implementation task to an AI agent.

### Continuity Templates

#### `15-project-audit-and-phase-reset-template.md`
Use this when an existing project feels messy and needs a structured reset before more development.

#### `16-handoff-and-continuation-template.md`
Use this when handing work to another session, another agent, or your future self.

### AI Prompt Pack

#### `prompts-README.md`
This explains the reusable prompt set for driving AI from idea analysis all the way to implementation and handoff.

#### `17-analyze-idea-prompt.md`
Use this to ask AI to deeply analyze a raw idea.

#### `18-generate-project-skeleton-prompt.md`
Use this to ask AI for the most suitable first project skeleton.

#### `19-generate-system-design-prompt.md`
Use this to ask AI for a practical system design.

#### `20-generate-feature-breakdown-prompt.md`
Use this to ask AI to break a project into concrete features and tasks.

#### `21-generate-agent-task-packet-prompt.md`
Use this to ask AI to convert a feature into a precise agent task packet.

#### `22-implementation-prompt.md`
Use this to tell AI or an agent to implement the work.

#### `23-project-audit-prompt.md`
Use this to ask AI for a project health review.

#### `24-handoff-prompt.md`
Use this to ask AI to generate a clean continuation note for the next session.

## Recommended Usage Order

If you are starting from scratch, use the files in this order:

1. `14-master-project-kickoff-template.md` or `06-idea-intake-and-feasibility-template.md`
2. `17-analyze-idea-prompt.md`
3. `01-ai-project-planning-guide.md`
4. `05-ai-project-brief-template.md`
5. `18-generate-project-skeleton-prompt.md` or `07-project-bootstrap-request-template.md`
6. `02-docs-structure-template.md`
7. `03-agents-template.md`
8. `04-task-management-template.md`
9. `19-generate-system-design-prompt.md` and `08-system-design-template.md`
10. `10-data-and-api-planning-template.md`
11. `11-roadmap-and-milestone-template.md`
12. `12-testing-release-and-operations-template.md`
13. `20-generate-feature-breakdown-prompt.md`
14. `09-feature-spec-template.md`
15. `21-generate-agent-task-packet-prompt.md` and `13-agent-task-packet-template.md`
16. `22-implementation-prompt.md`
17. `24-handoff-prompt.md` and `16-handoff-and-continuation-template.md`
18. `23-project-audit-prompt.md` or `15-project-audit-and-phase-reset-template.md` when needed

## Fastest Real-World Path

If your goal is speed with good structure, do this:

1. fill `14-master-project-kickoff-template.md`
2. paste it into AI using `17-analyze-idea-prompt.md`
3. ask for a repo skeleton using `18-generate-project-skeleton-prompt.md`
4. let AI generate docs, tasks, and AGENTS rules
5. use `20-generate-feature-breakdown-prompt.md` to break the MVP into tasks
6. use `21-generate-agent-task-packet-prompt.md` for the first task
7. use `22-implementation-prompt.md` to start coding

## Common Mistakes This Kit Helps Prevent

- letting scope live only in chat
- changing structure without recording why
- choosing a stack before the MVP is clear
- asking AI to do too much in one task
- forgetting to update docs after code changes
- treating future ideas as current commitments
- losing track of what was actually finished
- starting delivery without testing or release expectations
- continuing a messy project without a reset plan
- losing context between sessions
- giving AI vague prompts that produce vague results

## If You Are New To This

Do not try to perfect the whole system before starting. Build just enough structure to keep the project stable, then improve it as the project becomes clearer.

A good rule is:

- keep top-level structure stable
- keep tasks small
- keep docs current
- keep decisions recorded
- keep implementation requests precise
- keep session handoffs short but clear

That is usually enough to save a lot of time later.
