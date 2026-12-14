## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-task-management`): teaches AI assistants how to use the Task Management Editor and how to write Editor scripts that create, import, query and update projects and tasks with the same asset layout as the window, and how to troubleshoot common problems
  - `SKILL.md`: rules (Editor-only assembly, asset layout, saving, renaming pitfalls, due dates), workflow, quick reference and troubleshooting table
  - `references/api.md`: every type and member, asset layout, dialogs, date and sorting behaviour, saving, extending without editing the package, testing
  - `references/examples.md`: complete examples (vertical slice backlog, CSV import, TODO comments, overdue reminder, bulk edits with undo, release-blocker build check, renaming a project with its folder, tests)
  - `templates/`: starting points for a task store helper, menu commands, a Markdown report and a "My Tasks" window
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag and for the `.unitypackage`, Editor-only note, renaming and due date notes
- `ROADMAP.md` with planned features

### Changed
- Duplicate task titles are detected case-insensitively (like project names), because titles become asset file names
- `package.json`: keywords describe the package (`editor`, `task`, `project-management`) instead of `helpers`

### Fixed
- Deleting a project deleted the folder `Projects/{ProjectName}` by name: a project renamed to another project's name deleted that project's folder, and a project renamed to an empty name deleted the whole `Projects` folder. Now only the folder that contains the project asset is deleted
- New tasks are marked dirty after their fields are set, so the fields are saved to the task asset (before, only the project asset was marked dirty)
- The task list no longer throws `NullReferenceException` when a task asset was deleted by hand (missing entries are skipped) or the task list is null
- Creating a project no longer throws `NullReferenceException` when a `ProjectData` with an empty name exists (e.g. created via *Assets → Create*)
- README: the unit test bullet implied the window's controllers (project/task CRUD and sorting) are tested; it now describes what the tests actually cover (data assets and `EditorAssetUtility`)
- `.unitypackage`: the test assembly definition now references the Editor assembly shipped in the package (in 1.0.0 it pointed to a missing GUID, so the tests did not compile)

### Removed
- N/A

## [1.0.0] - 2026-01-29

### Added
- Introduced the Task Management Editor Window for creating and managing tasks directly inside Unity Editor.
- Added ProjectController for creating, selecting, renaming, and deleting project assets.
- Added TaskController for creating, editing, sorting, and deleting task assets.
- Implemented ScriptableObject-based architecture for persistent project and task data storage.
- Added sorting system (by Assignee, Priority, Status, Remaining Time).
- Added task time calculation (remaining and overdue days).
- Added EditorAssetUtility for creating or loading ScriptableObject assets safely.
- Added EditMode unit tests to validate task and project CRUD operations.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A