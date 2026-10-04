# Persistence

**English** · [[Türkçe|TR-Persistence]]

Workspace storage remains **version 1**. The loader validates entity records, IDs, references, timestamps, hierarchy constraints, relationship semantics, and dependency cycles before exposing saved data.

View preferences are stored separately from durable Workspace state. Derived Dashboard values, Knowledge section membership, and relationship summaries are not persisted.

A server/database choice is intentionally not locked yet. It will be selected after TDD 465 from the completed data model, query patterns, sync requirements, account model, and expected scale.
