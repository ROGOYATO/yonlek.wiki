# Bulk Task Movement

[English](Bulk-Task-Movement) | [TÃ¼rkÃ§e](TR-Bulk-Task-Movement)

YÃ¶nlek supports atomic bulk Project and List movement for selected Tasks. This page documents the browser-local behavior introduced by main commit ``9b53d79b18af163bce6c7f4c6c07f140351bfdeb``.

## Project movement

- One bulk Project command accepts the selected Task IDs and a target Project.
- Selected root Tasks carry their full subtrees with them.
- Repeated caller IDs are deduplicated.
- Moving across Projects clears List assignments that belonged to the previous Project.
- Moving a subtask away from an unselected parent is rejected instead of breaking the hierarchy.
- Task Activity records every actually moved Task in pre-mutation Workspace order.

```mermaid
flowchart LR
    S[Select visible Tasks] --> P[Choose target Project]
    P --> C[One bulk Project command]
    C --> U[Union selected subtrees]
    U --> V{Hierarchy valid?}
    V -->|No| X[Reject atomically]
    V -->|Yes| M[Move Tasks and clear incompatible Lists]
    M --> A[Append ordered Activity]
```

## List movement

A non-empty List may be applied only when every selected Task belongs to that List's Project. The UI therefore exposes compatible Lists only for a single-Project selection. For a cross-Project selection, the only available bulk List operation is explicit List clearing.

```mermaid
flowchart LR
    S[Selected Tasks] --> Q{One Project?}
    Q -->|Yes| L[Show compatible Lists plus No list]
    Q -->|No| N[Show No list only]
    L --> A[One bulk List command]
    N --> A
    A --> V[Validate whole selection]
    V --> M[Apply atomically]
    M --> H[Append ordered Activity]
```
## UI snapshot

![Bulk Task movement](ui-bulk-task-movement.png)
