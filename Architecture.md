# Architecture

Current browser-local flow:

`	ext
BrowserApp
  -> WorkspaceRoot
     -> UI panels / views
     -> WorkspaceCommands
        -> WorkspaceStore
           -> domain reducer / invariants
           -> versioned browser persistence

Workspace state
  -> pure reporting derivation
     -> pure Dashboard view model
        -> DashboardPanel
`

The domain layer owns validation and mutation semantics. UI components call WorkspaceCommands; they do not write storage directly. Derived Dashboard and Knowledge section presentation are not persisted.

The server/account/sync/database phase is intentionally deferred until the browser-local roadmap is complete and the full data model is reviewed again.

See [CONTRIBUTING.md](https://github.com/ROGOYATO/yonlek/blob/main/CONTRIBUTING.md) for the exact architectural contracts.