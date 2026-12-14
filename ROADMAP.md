# TaskManagement Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Safer renames and names

- Renaming a project also renames its folder and asset file (`AssetDatabase.MoveAsset` / `RenameAsset`), with empty and duplicate name checks.
- Editing a task title also renames its asset file, with a duplicate title check.
- Creating a project or task never reuses an existing asset file of another project/task (today `CreateOrLoadAsset` loads it, e.g. after a rename).
- Titles and project names with characters that are invalid in file names are turned into safe file names (the title text stays unchanged).
- Confirmation dialog before deleting a task.

## 1.3.0 — Public API for Editor scripts

- A public service (e.g. `TaskRepository`) to find, create, update and delete projects and tasks from code, so tools don't have to reproduce the window's asset layout (same behaviour as the skill's `TaskStore` template).
- Events (`ProjectsChanged`, `TasksChanged`) and a `Refresh()` so the open window reloads projects created from code.
- Date helpers (`TryGetDueDate`, `GetRemainingDays`, `IsOverdue`) using an invariant `yyyy-MM-dd` format instead of culture-dependent parsing.

## 1.4.0 — Window features

- Filters (status, assignee, category, text search) and hiding `Done` tasks.
- Sort by remaining time using parsed dates (tasks without a due date last) instead of the date text.
- Multi-line description field in the window; overdue highlighting that ignores `Done` tasks.
- Undo support for edits made in the window.
- Markdown/CSV export and CSV import.

## 2.0.0 — Breaking changes (only when needed)

- Store the due date as a serialized date (e.g. ticks or ISO string with a dedicated type) instead of a free string.
- Optional per-task GUID identity so titles no longer have to be unique.

## Ongoing

- Keep the AI agent skill (`Skills~/unity-task-management`) in sync with every API change.
- Add evaluation prompts for the skill (seed a backlog, CSV import, overdue report, build check, custom window) and check them on each release.
- More EditMode tests that exercise the controllers' behaviour, and continuous integration running them (e.g. GameCI).
