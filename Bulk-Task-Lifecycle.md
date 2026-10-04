# Bulk Task Lifecycle

[English](Bulk-Task-Lifecycle) | [Türkçe](TR-Bulk-Task-Lifecycle)

Yönlek supports atomic bulk restore and explicitly confirmed bulk deletion for Tasks. This page documents the browser-local behavior introduced by main commit ``d778d0f0eeb66cfea420881d8f527f25a8e44a65``.

## Operations

| Operation | Selection | Subtree behavior | Store boundary | Activity |
| --- | --- | --- | --- | --- |
| Bulk restore | Archived root Tasks | Restores each selected root and archived descendants | One dispatch | One ``task.restored`` entry per changed Task, in pre-mutation Workspace order |
| Bulk delete | Visible active Tasks | Deletes each selected root and descendants | One dispatch after confirmation | One ``task.deleted`` entry per removed Task, in pre-mutation Workspace order |

Duplicate caller IDs are deduplicated by subtree union. Bulk deletion also removes Task relationships and Goal links that reference deleted Tasks.

## Delete confirmation flow

```mermaid
flowchart LR
    S[Select visible active Tasks] --> D[Delete selected tasks]
    D --> C{Confirm?}
    C -->|Cancel| S
    C -->|Confirm| X[One bulk delete command]
    X --> R[Delete selected roots and descendants]
    R --> A[Append ordered Activity entries]
```

## Restore flow

```mermaid
flowchart LR
    A[Archived Task roots] --> S[Select one or more roots]
    S --> R[Restore selected archived tasks]
    R --> U[Union selected subtrees]
    U --> O[One bulk restore command]
    O --> E[Append ordered Activity entries]
```
## UI snapshot

![Bulk Task lifecycle](ui-bulk-task-lifecycle.png)
