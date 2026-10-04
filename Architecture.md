# Architecture

**English** · [[Türkçe|TR-Architecture]]

`mermaid
flowchart TD
    Browser[BrowserApp] --> Root[WorkspaceRoot]
    Root --> Views[Views and UI panels]
    Views --> Commands[WorkspaceCommands]
    Commands --> Store[WorkspaceStore]
    Store --> Domain[Domain reducer and invariants]
    Store --> Persistence[Versioned browser persistence]
    Store --> Reporting[Pure reporting]
    Reporting --> Dashboard[Dashboard view model]
`

The domain owns validation and mutation semantics. UI components call WorkspaceCommands; they do not write Workspace storage directly. Reporting, Dashboard values, Knowledge section grouping, and relationship summaries are derived.

The server/account/sync/database phase remains deferred until the browser-local roadmap is complete and the finished data model is reviewed again.

See [CONTRIBUTING.md](https://github.com/ROGOYATO/yonlek/blob/main/CONTRIBUTING.md) for the exact engineering contracts.
