# Bulk Tags and People

[English](Bulk-Tags-and-People) | [TÃ¼rkÃ§e](TR-Bulk-Tags-and-People)

YÃ¶nlek supports bulk Tag add/remove and Person assign/unassign operations for selected active Tasks. This page documents the browser-local behavior introduced by main commit ``da4feeea91d7461449c23dba8652a737d54758a1``.

## Behavior

- Bulk reference operations target only the explicitly selected visible Task IDs.
- Repeated Task IDs are deduplicated, so a Tag or Person reference is never duplicated by repeated caller input.
- Adding a Tag requires that Tag to exist when the operation is accepted.
- Assigning a Person requires that Person to exist when the operation is accepted.
- Removing a Tag or unassigning a Person is idempotent, including after that reference has already been deleted and cleaned from Tasks.
- Each bulk Tag/Person command uses one Workspace dispatch.
- These operations do not expand into Task subtrees and do not introduce a second assignment model.

```mermaid
flowchart LR
    S[Select visible Tasks] --> R[Choose Tag or Person]
    R --> O[Choose add/remove or assign/unassign]
    O --> C[One bulk command]
    C --> V{Adding or assigning?}
    V -->|Yes| E{Reference exists?}
    E -->|No| X[Reject whole operation]
    E -->|Yes| M[Update deduplicated Task IDs]
    V -->|No| M
```
## UI snapshot

![Bulk Tags and People](ui-bulk-tags-people.png)
