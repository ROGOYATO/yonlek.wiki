# Veri Modeli

[[English|Data-Model]] · **Türkçe**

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
    Workspace --> CustomField[Özel Alan]
    Workspace --> Relationship[Görev İlişkisi]
    Workspace --> Automation
    Workspace --> Goal
    Workspace --> Knowledge[Knowledge Belgesi]
`

Ana Workspace kayıtları Projects, Areas, Lists, Tasks/Subtasks, Checklists, Tags, yerel People/assignees, Custom Fields, Task ilişkileri, Activity History, Automations, Goals ve Knowledge belgeleridir.

Kesin alanlar ve kurallar için [FEATURES.md](https://github.com/ROGOYATO/yonlek/blob/main/FEATURES.md) ile domain kaynak/testleri esas alınmalıdır.
