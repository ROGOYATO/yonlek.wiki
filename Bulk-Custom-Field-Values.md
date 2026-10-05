# Bulk Custom Field Values

[English](Bulk-Custom-Field-Values) | [TÃ¼rkÃ§e](TR-Bulk-Custom-Field-Values)

YÃ¶nlek supports bulk set/clear for editable Custom Field values on selected active Tasks. This page documents the browser-local behavior introduced by main commit ``e27991fe376d1376cfc042ea05f591dc7f1ddbe6``.

## Supported value types

- Text uses the existing trim normalization.
- Number requires a finite numeric value.
- Checkbox requires a boolean value.
- Date keeps exact ``YYYY-MM-DD`` calendar validation.
- Select requires an option ID that currently exists on that field.
- Formula remains derived/read-only and is not offered by the bulk editor.

The reducer validates the field/value before mapping selected Tasks. Repeated caller Task IDs are deduplicated by the selection set. Type migration keeps the existing rule that incompatible stored values are cleared before later writes. Every bulk Custom Field command crosses the Workspace store boundary once.

```mermaid
flowchart LR
    S[Select visible Tasks] --> F[Choose editable Custom Field]
    F --> V[Enter typed value or choose Clear]
    V --> N[Existing field normalizer]
    N -->|Invalid| X[Reject whole operation]
    N -->|Valid| D[Deduplicate selected Task IDs]
    D --> M[One bulk Workspace dispatch]
```
## UI snapshot

![Bulk Custom Field Values](ui-bulk-custom-field-values.png)
