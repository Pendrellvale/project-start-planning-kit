# Data And API Planning Template

## Purpose

Use this template when a project needs explicit planning for entities, storage, interfaces, and service boundaries.

## Template

```md
# Data And API Plan

## 1. Main Entities
### [Entity Name]
- Purpose:
- Fields:
- Required fields:
- Validation rules:
- Relationships:

## 2. Derived Or Computed Values
- [value]
- [value]

## 3. Storage Strategy
- primary storage:
- cache if any:
- persistence requirements:
- backup expectations:

## 4. API Or Service Surface
### [Endpoint or Service Name]
- Purpose:
- Input:
- Output:
- Errors:
- Auth:

## 5. Data Lifecycle
- how data is created:
- how data is updated:
- how data is archived or deleted:

## 6. Access Control
- who can read:
- who can write:
- who can delete:

## 7. Migration Or Versioning Notes
- [note]

## 8. Data Risks
- [risk]
- [risk]
```

## Best Use

Use this when the app moves beyond trivial local state.
