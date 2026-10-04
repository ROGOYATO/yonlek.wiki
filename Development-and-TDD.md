# Development and TDD

Development uses strict test-first cycles:

1. Add the focused failing test (RED).
2. Implement only enough behavior to make it pass (GREEN).
3. Refactor only after GREEN.
4. Run focused regression, build, zero-warning lint, and the unchanged full suite.
5. Commit and non-force push only after all gates pass.

Tests are never weakened merely to make implementation pass. A questionable existing test requires explicit approval before modification.

The complete historical record is [TDD_LOG.md](https://github.com/ROGOYATO/yonlek/blob/main/TDD_LOG.md).