# Bulk Task Dates

[English](Bulk-Task-Dates) | [TÃ¼rkÃ§e](TR-Bulk-Task-Dates)

YÃ¶nlek supports atomic bulk start-date and due-date changes for selected active Tasks. This page documents the browser-local behavior introduced by main commit ``67b1f1dd37ee9f8b73539ac1a15735cf19ea8e56``.

## Behavior

- A bulk date operation targets the explicitly selected Task IDs; it does not expand into Task subtrees.
- Start dates and due dates can each be set or cleared across the selection.
- Repeated caller IDs are deduplicated by the reducer/Activity path.
- Every selected Task is validated through the existing single-Task date rules before the Workspace accepts the operation.
- If one selected Task would violate calendar or start/due range rules, the whole bulk operation is rejected.
- Clearing a due date keeps the existing single-Task behavior: a recurrence rule that requires a due date is removed with it.
- Each bulk date command crosses the Store boundary with one dispatch.
- Task Activity records changed Tasks in pre-mutation Workspace order.

```mermaid
flowchart LR
    S[Select visible Tasks] --> D[Choose start or due date action]
    D --> C[One bulk date command]
    C --> V[Build candidate updates with single-Task date helpers]
    V --> Q{Every selected Task valid?}
    Q -->|No| X[Reject whole operation]
    Q -->|Yes| M[Apply all date changes]
    M --> A[Append ordered Activity]
```

## Clearing dates

Start-date clearing removes only the start date. Due-date clearing also removes recurrence when present, matching the existing Task due-date invariant.
## UI snapshot

![Bulk Task dates](ui-bulk-task-dates.png)
