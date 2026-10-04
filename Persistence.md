# Persistence

The browser-local product currently uses versioned local Workspace storage. Storage version remains **1** at the current checkpoint.

The persistence boundary validates the stored Workspace before accepting it. Browser view preferences are stored separately. Derived Dashboard values and derived Knowledge UI section membership are not persisted.

A server/database choice has **not** been locked. After the browser-local roadmap is complete, the product will be summarized again and the database will be selected from the actual final data model, query patterns, sync requirements, account model, and expected scale.

See [README.md](https://github.com/ROGOYATO/yonlek/blob/main/README.md) and [CONTRIBUTING.md](https://github.com/ROGOYATO/yonlek/blob/main/CONTRIBUTING.md).