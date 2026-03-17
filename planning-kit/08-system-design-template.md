# System Design Template

## Purpose

Use this template to define the system at a level that is detailed enough for implementation but not overloaded with speculative architecture.

## Template

```md
# System Design

## 1. System Summary
[short description]

## 2. Main Modules
- [module name]: [responsibility]
- [module name]: [responsibility]
- [module name]: [responsibility]

## 3. User Flows Supported
- [flow]
- [flow]
- [flow]

## 4. System Boundaries
Included:
- [responsibility]

Not included:
- [responsibility]

## 5. Data Flow
[describe how data moves through the system]

## 6. External Integrations
- [service]
- [service]

## 7. Auth And Permissions
[none / simple / role-based / custom]
Explain:

## 8. Reliability Needs
- expected usage:
- failure tolerance:
- backup or recovery expectation:

## 9. Performance Needs
- expected users:
- expected traffic:
- slowest acceptable response:

## 10. Security Notes
- [sensitive data]
- [access control need]
- [audit or logging need]

## 11. Architectural Constraints
- [constraint]
- [constraint]

## 12. Open Questions
- [question]
- [question]
```

## Best Use

Use this after requirements are mostly known and before large implementation phases.
