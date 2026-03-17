# Prompt: Generate Agent Task Packet

## Use Case

Use this when you want AI to convert a feature request into a precise implementation packet for an agent.

## Prompt Template

```md
Act as a technical lead preparing a bounded implementation task for an AI coding agent.

Based on the feature context below, generate a complete Agent Task Packet.

Make it precise enough that the agent can implement without guessing, but small enough to avoid scope creep.

Include:
- objective
- why it matters
- files or modules likely affected
- allowed scope
- forbidden scope
- acceptance criteria
- testing requirements
- documentation updates required
- areas that require escalation before change

Output format:
Use the structure of an Agent Task Packet in Markdown.

Feature context:
[paste feature context here]
```
