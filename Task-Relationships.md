# Task Relationships

**English** · [[Türkçe|TR-Task-Relationships]]

Task relationships are Workspace-level edges between stable Task IDs.

| Type | Direction | Inverse browser view | Cycle rule |
| --- | --- | --- | --- |
| locks | directional | Blocked by | dependency cycles rejected |
| 
elated | symmetric | same relation from either Task | no dependency cycle semantics |
| duplicates | directional | Duplicated by | no dependency cycle semantics |
| 
eferences | directional | Referenced by | no dependency cycle semantics |

`mermaid
flowchart LR
    A[Task A] -->|blocks| B[Task B]
    A -->|duplicates| C[Task C]
    A -->|references| D[Task D]
    A ---|related| E[Task E]
`


elated canonicalizes endpoint order because it is symmetric. duplicates and 
eferences preserve source/target orientation. Relationship summaries are derived and are not persisted separately.

Deleting a Task or Project removes relationship edges that point to deleted Tasks. Archiving keeps relationship edges intact so they return with the same Task identities after restore.

See [README.md](https://github.com/ROGOYATO/yonlek/blob/main/README.md) and [FEATURES.md](https://github.com/ROGOYATO/yonlek/blob/main/FEATURES.md).
