# Prompt: Analyze Idea

## Use Case

Use this when you only have a project concept and want AI to evaluate it thoroughly before any repo is created.

## Prompt Template

```md
I want you to act like a senior product strategist, technical lead, and solo-founder advisor.

I will give you a rough software project idea. Your job is to help me evaluate it as if I am a solo developer trying to build something at small-company quality.

Please do all of the following:
- clarify what problem the project really solves
- infer likely user types and usage scenarios
- identify hidden complexity I may not have considered
- recommend the smallest practical MVP
- separate must-have, should-have, and later features
- identify major technical, product, and maintenance risks
- recommend what kind of product this should start as: web app, desktop app, mobile app, API, CLI, automation tool, or other
- explain whether this idea is realistically suitable for a solo developer
- point out anything I should explicitly postpone
- list open questions I should answer before implementation

Output format:
1. Project interpretation
2. Recommended MVP
3. Hidden complexity and risks
4. Recommended product shape
5. What to postpone
6. Open questions
7. Suggested next step

Here is the idea:
[paste your idea here]
```
