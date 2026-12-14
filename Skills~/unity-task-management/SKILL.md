---
name: unity-task-management
description: Plan, create, query and automate projects and tasks in a Unity project that uses the TaskManagement package (com.emreemiroglu.taskmanagement), an Editor-only, ScriptableObject-based task tracker opened from Tools → Task Management Editor. Use whenever the user wants to set up or use the Task Management Editor window, create projects or tasks (sprint backlog, milestone, bug list, vertical slice plan) from code or from a CSV / Markdown / TODO-comment source, bulk-edit status, priority, category, assignee or due date, list overdue or high-priority tasks, export a task report, warn about open tasks before a build, embed the ProjectController / TaskController UI in their own EditorWindow, or write EditMode tests for task data. Also use when debugging "The type or namespace name 'TaskManagement' could not be found" (runtime code or an asmdef without the reference), tasks or projects that do not show up in the window, task fields that are empty after restarting the Editor, a new task that overwrote an existing one, duplicated or missing tasks after renaming, "Invalid date format" or wrong "days left/overdue" values, wrong sort order by remaining time, NullReferenceException in the window, or the Duplicate Project / Duplicate Task / Invalid Project Name dialogs, and when the code references ProjectData, TaskData, TaskStatus, TaskPriority, SortOption, ProjectController, TaskController, EditorAssetUtility, CreateOrLoadAsset, TaskManagementEditor, TaskManagementProjectsPath or the TaskManagement.Editor namespace.
---

# Unity TaskManagement

TaskManagement (`com.emreemiroglu.taskmanagement`, Unity 6000.2+) is a small **Editor-only**
project/task tracker. Projects and tasks are `ScriptableObject` assets inside the Unity project,
so they live in version control next to the game. Everything is in the assembly
`TaskManagement.Editor` (Editor platform only):

| Type | Namespace | Kind | What it is |
|---|---|---|---|
| `ProjectData` | `TaskManagement.Editor.Data` | `ScriptableObject` | `ProjectName` + `List<TaskData> Tasks` |
| `TaskData` | `TaskManagement.Editor.Data` | `ScriptableObject` | `Title`, `Description`, `Status`, `Priority`, `Category`, `Assignee`, `DueDate` (string `yyyy-MM-dd`) |
| `TaskStatus` | `TaskManagement.Editor.Enums` | enum | `ToDo`, `InProgress`, `Done` |
| `TaskPriority` | `TaskManagement.Editor.Enums` | enum | `Low`, `Normal`, `High` |
| `SortOption` | `TaskManagement.Editor.Enums` | enum | `None`, `Assignee`, `Priority`, `Status`, `RemainingTime` |
| `EditorAssetUtility` | `TaskManagement.Editor.Utilities` | static class | `CreateOrLoadAsset<T>(folder, fileName)` |
| `ProjectController` | `TaskManagement.Editor.Controllers` | IMGUI controller | Loads projects; draws selector, creation prompt, rename/delete UI |
| `TaskController` | `TaskManagement.Editor.Controllers` | IMGUI controller | Draws sort toolbar, task list, add/edit sections |
| `TaskManagementEditor` | `TaskManagement.Editor.Window` | `EditorWindow` | *Tools → Task Management Editor* |

Asset layout written by the window (and expected by it):

```
Assets/TaskManagement/Projects/                 ← ProjectController.TaskManagementProjectsPath
└── {ProjectName}/
    ├── {ProjectName}.asset                     ← ProjectData (file named at creation)
    └── Tasks/
        └── {Title}.asset                       ← TaskData (file named at creation)
```

Your job with this skill: help the user use the window, and write **Editor scripts** (menu
items, importers, reports, build checks, custom windows) that read and write these assets the
same way the window does — without editing the package — and tell the user which editor steps
remain.

## Hard rules

1. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.taskmanagement` in `Packages/manifest.json`
     (or `Packages/packages-lock.json`), or for `Assets/TaskManagement/Editor/` when imported as a
     `.unitypackage`. If missing, tell the user to add it via
     *Package Manager → Add package from git URL* → `https://github.com/Emre-Emiroglu/TaskManagement.git`.
   - The assembly `TaskManagement.Editor` is **Editor-only** (`includePlatforms: ["Editor"]`).
     Only Editor code can use it: scripts in a folder named `Editor` (compiled into
     `Assembly-CSharp-Editor`, which auto-references it) or an asmdef with
     `"includePlatforms": ["Editor"]` that lists `"TaskManagement.Editor"` in `references`.
     Runtime/game code (scripts outside `Editor` folders, a runtime asmdef, anything that ends up
     in a player build) **cannot** use it → `CS0246: The type or namespace name 'TaskManagement'
     could not be found`. Don't work around it with `#if UNITY_EDITOR` blocks in game scripts;
     put the code in Editor code. If the game needs task data at runtime, export it
     (JSON/`TextAsset`) from an Editor script.
   - Add `using TaskManagement.Editor.Data;` / `...Enums;` / `...Utilities;` / `...Controllers;` as needed.
2. **Never edit the package.** It is read-only under `Packages/` / `Library/PackageCache/` and
   overwritten on update. Missing feature → project-side Editor script (see
   `references/api.md#extending-without-editing-the-package`). The window's sorting, date and
   validation helpers are `private`; reimplement them in your code when needed (exact behaviour
   in `references/api.md`).
3. **Write assets exactly like the window does**, or the window won't behave:
   - project: `EditorAssetUtility.CreateOrLoadAsset<ProjectData>($"{ProjectController.TaskManagementProjectsPath}{name}", name)`,
     then set `ProjectName`, `Tasks = new List<TaskData>()`;
   - task: `CreateOrLoadAsset<TaskData>($"{...ProjectsPath}{project.ProjectName}/Tasks", title)`,
     set the fields, `project.Tasks.Add(task)`;
   - then `EditorUtility.SetDirty(task)` **and** `EditorUtility.SetDirty(project)`, and
     `AssetDatabase.SaveAssets()`. Changing fields from code without `SetDirty` is not saved to
     disk — values are gone after an Editor restart. (Package 1.0.0's own *Add* button forgot
     `SetDirty(task)`; fixed in 1.1.0.)
   - A task belongs to a project **only** through `ProjectData.Tasks`. A `TaskData` asset that
     is not in that list is invisible in the window; a task in the list but stored elsewhere still works.
4. **`CreateOrLoadAsset` loads an existing file instead of creating a new one.** If
   `{folder}/{fileName}.asset` already exists, you get *that* asset back. Renaming a project or
   editing a task title in the window changes only the field, **not** the file/folder name, so
   titles and file names drift apart. Before creating, check both: an existing task with the same
   title (case-insensitive, like the window) **and** an existing file at the target path — use
   `AssetDatabase.GenerateUniqueAssetPath` or a different file name, otherwise you overwrite and
   double-add another task. Also: never add the same `TaskData` twice to `Tasks`.
5. **Titles and project names become file/folder names.** Strip characters that are invalid in
   file names (`/ \ : * ? " < > |`) and leading/trailing spaces/dots for the *file name*; keep the
   original text in `Title`/`ProjectName`. A `/` in a title creates a sub-folder or fails.
   Empty/whitespace project names are rejected by the window ("Invalid Project Name").
6. **Due dates are strings.** The window writes `yyyy-MM-dd` (`DateTime.Now.ToString("yyyy-MM-dd")`)
   and parses with culture-dependent `DateTime.TryParse`. Always write `yyyy-MM-dd`
   (`date.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture)`); an empty string means "no due
   date". *Remaining time* sorting is an **ordinal string sort of `DueDate`**, so only
   `yyyy-MM-dd` sorts chronologically, and tasks without a date come first when ascending.
7. **The open window caches the project list.** `LoadProjects()` runs only in the window's
   `OnEnable` (open, domain reload). Projects created from code appear after reopening the window
   (or the next script recompile); tasks added to an already listed project appear on the next
   repaint. Its controllers keep their state (selected project, sort, edit fields) in memory only.
8. **Don't delete task assets by hand.** Deleting `{Title}.asset` in the Project window leaves a
   missing (`null`) entry in `ProjectData.Tasks`; 1.0.0 throws `NullReferenceException` in the
   window, 1.1.0+ skips it. Delete through the window, or `project.Tasks.Remove(task)` +
   `AssetDatabase.DeleteAsset(path)` + `SetDirty(project)`; clean up with
   `project.Tasks.RemoveAll(t => !t)`.
9. **All `ProjectData` assets in the project are listed**, wherever they are
   (`AssetDatabase.FindAssets("t:ProjectData")`), including ones made with *Assets → Create →
   TaskManagement → ProjectData*. Assets created that way have an empty `ProjectName`; tasks
   added to them still go to `Projects/{ProjectName}/Tasks`. Prefer the window or the code above.
10. **Follow the package's code style** in code you write next to it: `sealed` classes (or
    `static` for utility classes), `#region Constants / Fields / Getters / Executes / MenuItems`
    blocks, `_camelCase` private fields, `[SerializeField] private` fields exposed through
    properties, XML `<summary>` docs — unless the project clearly uses another style; then match it.

## Workflow: automating tasks with an Editor script

1. **Explore.** Find the project's Editor code (`Assets/**/Editor/`, Editor-only asmdefs such as
   `{Game}.Editor.asmdef`), its namespace and menu root (e.g. `Tools/{Game}/...`), and existing
   projects (`Assets/TaskManagement/Projects/*/`). Read the relevant `ProjectData`/`TaskData`
   assets if the user refers to existing tasks.
2. **Pick the place.** An Editor-only asmdef → add `"TaskManagement.Editor"` to its `references`.
   No asmdef → put the script in any folder named `Editor`.
3. **Write the code** from `templates/` (placeholders in `templates/README.md`):
   `TaskStore.cs.txt` (find/create projects and tasks safely — the base for everything else),
   `TaskMenu.cs.txt` (menu commands), `TaskReport.cs.txt` (Markdown report),
   `TaskWindow.cs.txt` (own window reusing the package controllers). Check the files don't exist yet.
4. **Mutate assets safely:** `SetDirty` every changed asset and call `AssetDatabase.SaveAssets()`
   once at the end; use `Undo.RecordObject(asset, "...")` before changing existing tasks if the
   user should be able to undo; ask before deleting tasks or projects.
5. **Finish with the editor steps** for the user: let scripts compile, run the menu item, reopen
   *Tools → Task Management Editor* to see new projects, and commit `Assets/TaskManagement/Projects/`
   (assets + `.meta` files) so the team shares the board.

Complete examples (seeding a sprint backlog, CSV import, TODO-comment scan, overdue report,
bulk edits, pre-build check, custom window, tests): `references/examples.md`. Exact API,
defaults and edge cases: `references/api.md`.

## Using the window

- Open: *Tools → Task Management Editor* (min size 960×540).
- No projects → creation prompt (name field, default `NewProject`, *Create new project*).
- Toolbar: *Active Project* popup, name field + *Create new project*.
- *Edit Project*: rename (saved on every keystroke; the folder/asset file keep their old name),
  *Delete Project* (confirmation; deletes the project, its tasks and its folder).
- *Sort by* popup + ↑/↓ toggle; task cards with *Edit* / *Delete* (no confirmation for tasks).
- *Add New Task* / *Edit Task*: Title, Description, Status, Priority, Category, Assignee,
  Due Date (+ *Today*, *+1*, *-1* buttons) and a live remaining-time hint.

## Quick reference

```csharp
using System.Collections.Generic;
using TaskManagement.Editor.Controllers;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using TaskManagement.Editor.Utilities;
using UnityEditor;

const string root = ProjectController.TaskManagementProjectsPath; // "Assets/TaskManagement/Projects/"

ProjectData project = EditorAssetUtility.CreateOrLoadAsset<ProjectData>($"{root}Vertical Slice", "Vertical Slice");
project.ProjectName = "Vertical Slice";
project.Tasks ??= new List<TaskData>();

TaskData task = EditorAssetUtility.CreateOrLoadAsset<TaskData>($"{root}{project.ProjectName}/Tasks", "Player jump");
task.Title = "Player jump";
task.Status = TaskStatus.ToDo;
task.Priority = TaskPriority.High;
task.Category = "Gameplay";
task.Assignee = "Alex";
task.DueDate = "2026-12-20";            // yyyy-MM-dd, "" = no due date

if (!project.Tasks.Contains(task))
    project.Tasks.Add(task);

EditorUtility.SetDirty(task);
EditorUtility.SetDirty(project);
AssetDatabase.SaveAssets();
```

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| `CS0246: The type or namespace name 'TaskManagement' could not be found` | Code is in a runtime assembly (not an `Editor` folder) or its Editor asmdef lacks `"TaskManagement.Editor"` in `references`. Move it to Editor code. |
| Build fails with `TaskManagement` / `UnityEditor` errors | Runtime code references the package; it is Editor-only. Export data instead. |
| Project created from code is not in the *Active Project* popup | The window caches the list (`LoadProjects` only in `OnEnable`); reopen the window. |
| Task asset exists but is not shown | Not in `ProjectData.Tasks`, or added without `SetDirty(project)` and lost on restart. |
| Task fields empty after restarting the Editor | Fields set from code without `EditorUtility.SetDirty(task)` (also the 1.0.0 *Add* button). |
| Adding a task replaced another task / the same task appears twice | `CreateOrLoadAsset` found an existing `{Title}.asset` (a task renamed in the window, or a title differing only in case in 1.0.0) and the loaded asset was added again. Check the file path first. |
| Dialog "Duplicate Task" | A task with that title (case-insensitive since 1.1.0, case-sensitive in 1.0.0) is already in the project. |
| Dialog "Duplicate Project" / "Invalid Project Name" | Project name already used (case-insensitive) / empty or whitespace. |
| Creating a project emptied another project's task list | That project had been renamed and the new name equals its old file name; `CreateOrLoadAsset` reused its asset and the window reset `Tasks`. Check `Projects/{name}/{name}.asset` before creating. |
| Renamed project: new tasks in another folder | Renaming changes only `ProjectName`; new tasks go to `Projects/{NewName}/Tasks`, old ones stay in the old folder. Works, but rename folders with `AssetDatabase.MoveAsset` if you want them aligned. |
| Deleting a project removed another project's folder (or all of `Projects/`) | 1.0.0 deleted the folder `Projects/{ProjectName}` by name, so a project renamed to another project's name (or to an empty name) deleted the wrong folder. 1.1.0 deletes only the folder that contains the project asset. |
| "Invalid date format" under a task | `DueDate` not parseable by `DateTime.TryParse` in the current culture; write `yyyy-MM-dd`. |
| Sort by *Remaining time* looks random | It sorts the `DueDate` **string**; use `yyyy-MM-dd`. Empty dates sort first (ascending). |
| "1 day overdue" for a task due today | Due date includes a time or was parsed in another culture; use date-only `yyyy-MM-dd`. |
| `NullReferenceException` in `TaskController.DrawTaskList` / *Add* (1.0.0) | A task asset was deleted by hand (missing entry) or `Tasks` is null; update to 1.1.0 and `project.Tasks.RemoveAll(t => !t)`. |
| `NullReferenceException` in `ProjectExists` when creating a project (1.0.0) | A `ProjectData` with empty `ProjectName` (made via *Assets → Create*) exists; fixed in 1.1.0, or give it a name. |
| Unity package import put code in `Assets/TaskManagement/` | Expected for the `.unitypackage`; your data lives in `Assets/TaskManagement/Projects/` next to it — don't delete the whole folder when updating. |

## Tests

Use EditMode tests in an Editor-only test asmdef that references `TaskManagement.Editor`,
`UnityEngine.TestRunner`, `UnityEditor.TestRunner`, with `overrideReferences: true` +
`nunit.framework.dll` and `defineConstraints: ["UNITY_INCLUDE_TESTS"]`. Create data with
`ScriptableObject.CreateInstance<TaskData>()` when no file is needed (destroy with
`Object.DestroyImmediate` in `[TearDown]`); when assets are needed use a dedicated root such as
`Assets/{Game}Tests/TaskData/` and remove it with `AssetDatabase.DeleteAsset` in `[TearDown]` —
never point tests at `Assets/TaskManagement/Projects/`. The controllers' logic (sorting, dates,
validation) is private and IMGUI-bound; test your own code instead.
See `references/examples.md#8-tests`.
