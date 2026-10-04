# Data Model

Major browser-local Workspace records currently include:

- Projects, Areas, Lists, Tasks, subtasks, Checklists
- Tags, People/assignees, Custom Fields
- Task relationships and archive lifecycle
- Activity History
- Automations
- Goals and Goal-to-Task links
- Knowledge documents (
ote / doc, optional Project link, source-of-truth marker)

Knowledge documents are grouped in the browser as Notes, Docs, or Wiki. Source-of-truth is stored on the document; visible section membership is derived.

For exact fields and invariants, use [FEATURES.md](https://github.com/ROGOYATO/yonlek/blob/main/FEATURES.md) and the domain source/tests in the repository.