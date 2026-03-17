# Prompt: Generate Project Skeleton

## Use Case

Use this after the idea is validated and you want AI to generate a practical initial project skeleton.

## Prompt Template

```md
I want you to act like a senior software architect helping a solo developer bootstrap a project at small-company quality.

Based on the project concept below, generate the most suitable initial project skeleton.

Your output must be practical, not overengineered. It should be designed so that AI agents can continue development efficiently later.

Please include:
- recommended project type and stack
- recommended top-level folder structure
- recommended `docs/` structure
- recommended `tasks/` structure
- recommended `AGENTS.md` rules
- which modules should exist from day one
- which modules should be deferred
- what should be stable early vs flexible later
- key architecture decisions that should be recorded immediately
- likely risks and blind spots I may not have considered
- the best next 5 implementation steps

Also optimize for:
- future extensibility without premature overengineering
- easy AI onboarding in later sessions
- clear separation of stable structure vs evolving implementation
- solo developer maintainability

Output format:
1. Recommended project shape
2. Recommended stack
3. Folder structure
4. Docs and task structure
5. AGENTS rules summary
6. Key risks and tradeoffs
7. First implementation steps

Project concept:
[paste project concept or project brief here]
```
