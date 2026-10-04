# Data Model

**English** · [[Türkçe|TR-Data-Model]]

`mermaid
flowchart LR
    Workspace --> Area
    Workspace --> Project
    Project --> List
    Project --> Task
    Task --> Subtask
    Task --> Checklist
    Workspace --> Tag
    Workspace --> Person
    Workspace --> CustomField[Custom Field]
    Workspace --> Relationship[Task Relationship]
    Workspace --> Automation
    Workspace --> Goal
    Workspace --> Knowledge[Knowledge Document]
`

Major Workspace records include Projects, Areas, Lists, Tasks/Subtasks, Checklists, Tags, local People/assignees, Custom Fields, Task relationships, Activity History, Automations, Goals, and Knowledge documents.

For exact fields and invariants, use [FEATURES.md](https://github.com/ROGOYATO/yonlek/blob/main/FEATURES.md) and the domain source/tests.
