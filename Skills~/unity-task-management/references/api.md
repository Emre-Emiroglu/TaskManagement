# TaskManagement API reference

Package: `com.emreemiroglu.taskmanagement` · Assembly: `TaskManagement.Editor`
(Editor platform only, auto-referenced, no dependencies) · Namespaces:
`TaskManagement.Editor.Data`, `.Enums`, `.Utilities`, `.Controllers`, `.Window`.

## Contents
- [Assembly and where code can live](#assembly-and-where-code-can-live)
- [Asset layout](#asset-layout)
- [ProjectData](#projectdata)
- [TaskData](#taskdata)
- [Enums](#enums)
- [EditorAssetUtility](#editorassetutility)
- [ProjectController](#projectcontroller)
- [TaskController](#taskcontroller)
- [TaskManagementEditor (window)](#taskmanagementeditor-window)
- [Dates and remaining time](#dates-and-remaining-time)
- [Sorting](#sorting)
- [Validation and dialogs](#validation-and-dialogs)
- [Renaming and file names](#renaming-and-file-names)
- [Saving, dirtiness and undo](#saving-dirtiness-and-undo)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Assembly and where code can live

`TaskManagement.Editor.asmdef`: `includePlatforms: ["Editor"]`, `autoReferenced: true`, no references.

| Your code is in… | Can use TaskManagement? |
|---|---|
| A folder named `Editor` without an asmdef (`Assembly-CSharp-Editor`) | Yes (auto-referenced) |
| An asmdef with `"includePlatforms": ["Editor"]` | Yes, after adding `"TaskManagement.Editor"` to `references` (custom asmdefs never get auto-references) |
| Game code (`Assembly-CSharp`, runtime asmdefs) | No — the assembly does not exist in player builds |
| Test asmdef (Editor-only) | Yes, list `"TaskManagement.Editor"` in `references` |

Example Editor asmdef (the style used by the owner's projects, e.g. `CoreGameTemplate.Editor`):

```json
{
    "name": "MyGame.Editor",
    "rootNamespace": "MyGame.Editor",
    "references": [
        "TaskManagement.Editor"
    ],
    "includePlatforms": [
        "Editor"
    ],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": false,
    "precompiledReferences": [],
    "autoReferenced": true,
    "defineConstraints": [],
    "versionDefines": [],
    "noEngineReferences": false
}
```

References by name (`"TaskManagement.Editor"`) work for both UPM and `.unitypackage`
installs; a `"GUID:..."` reference must match the `.meta` of the asmdef that is actually in the
project (UPM: `9f55f934b9038404183dc6b42737e31d`; the `.unitypackage` asset has its own GUID).

## Asset layout

`ProjectController.TaskManagementProjectsPath = "Assets/TaskManagement/Projects/"` (public
`const`, trailing slash). The window creates:

| Asset | Path | File name fixed at |
|---|---|---|
| `ProjectData` | `Assets/TaskManagement/Projects/{ProjectName}/{ProjectName}.asset` | project creation |
| `TaskData` | `Assets/TaskManagement/Projects/{ProjectName}/Tasks/{Title}.asset` | task creation (uses the project's **current** `ProjectName`) |

- The folders are created with `System.IO.Directory.CreateDirectory` when missing.
- Installed from the `.unitypackage`, the package code is in `Assets/TaskManagement/` too
  (`Editor/`, `Tests/`, …); data and code share the root folder.
- Package tests use `Assets/TaskManagement/TestData/` and delete it in `SetUp`/`TearDown`.
- Assets are plain YAML `ScriptableObject`s — commit them with their `.meta` files.

## ProjectData

`[CreateAssetMenu(fileName = "ProjectData", menuName = "TaskManagement/ProjectData", order = 1)]`
`public sealed class ProjectData : ScriptableObject`

| Member | Behaviour |
|---|---|
| `string ProjectName { get; set; }` | Serialized `projectName`. Display name. Setting it does **not** rename the asset or folder. |
| `List<TaskData> Tasks { get; set; }` | Serialized `tasks`. The only link between a project and its tasks. May contain missing (`null`) entries if task assets were deleted by hand. Assign a new list when creating a project from code (`project.Tasks ??= new List<TaskData>()`). |

No other logic. The list order is the creation order; the window sorts a copy for display.

## TaskData

`[CreateAssetMenu(fileName = "TaskData", menuName = "TaskManagement/TaskData", order = 1)]`
`public sealed class TaskData : ScriptableObject`

| Property | Type | Window field | Notes |
|---|---|---|---|
| `Title` | `string` | Title | Required by the window (non-whitespace), unique per project (case-insensitive since 1.1.0). Not linked to the file name after creation. |
| `Description` | `string` | Description | `[TextArea(2, 16)]` in the Inspector; single-line `TextField` in the window. |
| `Status` | `TaskStatus` | Status | Default `ToDo`. |
| `Priority` | `TaskPriority` | Priority | Default `Low` (enum default and the window's default). |
| `Category` | `string` | Category | Free text (e.g. `Gameplay`, `UI`, `Bug`). |
| `Assignee` | `string` | Assignee | Free text. |
| `DueDate` | `string` | Due Date | `yyyy-MM-dd` by convention; empty = none. See [Dates](#dates-and-remaining-time). |

All are simple get/set wrappers around `[SerializeField] private` fields; setting them does not
mark the asset dirty.

## Enums

```csharp
public enum TaskStatus   { ToDo, InProgress, Done }
public enum TaskPriority { Low, Normal, High }
public enum SortOption   { None, Assignee, Priority, Status, RemainingTime }
```

Values are serialized as integers: never reorder or insert values in the middle (project-side
copies of these enums in reports should map by name).

## EditorAssetUtility

`public static class EditorAssetUtility`

`public static T CreateOrLoadAsset<T>(string path, string fileName) where T : ScriptableObject`

1. `fullPath = Path.Combine(path, fileName + ".asset")`.
2. `AssetDatabase.LoadAssetAtPath<T>(fullPath)` → if found, **returns the existing asset** (no
   fields reset, nothing saved).
3. Otherwise creates the folder on disk if needed (`Directory.CreateDirectory`),
   `ScriptableObject.CreateInstance<T>()`, sets `asset.name = fileName`,
   `AssetDatabase.CreateAsset(asset, fullPath)` and `AssetDatabase.SaveAssets()`.

Edge cases:
- `path` is a folder path relative to the project (`Assets/...`), without the file name. A
  trailing slash is fine.
- `fileName` must be a valid file name; `/` or `\` in it create/require sub-folders, other
  invalid characters make `CreateAsset` fail (error in the Console, the returned object is not an asset).
- A different asset type already at `fullPath` → `LoadAssetAtPath<T>` returns `null` and
  `CreateAsset` fails because the path is taken.
- Generic: works for any `ScriptableObject` (handy for your own report/settings assets).

## ProjectController

`public sealed class ProjectController` — IMGUI controller used by the window. Construct with
`new ProjectController()`; call `LoadProjects()` before drawing.

| Member | Behaviour |
|---|---|
| `const string TaskManagementProjectsPath` | `"Assets/TaskManagement/Projects/"` |
| `ProjectData ProjectData { get; }` | The selected project, or `null` (no projects / invalid index). Initially index `-1` → `null` until a selector is drawn or a project is created. |
| `void LoadProjects()` | Clears the cached list and loads **every** `ProjectData` in the project (`AssetDatabase.FindAssets("t:ProjectData")`, in AssetDatabase order). Keeps the selected index. |
| `bool DrawProjectCreationPrompt()` | If there are no projects: draws the info box, a *Project Name* field (default `NewProject`) and *Create new project*; returns `true` (caller should stop drawing). Otherwise draws nothing and returns `false`. |
| `void DrawProjectSelector()` | Toolbar: *Active Project* popup (clamps the selected index, so it selects index 0 the first time), name field and *Create new project*. |
| `void DrawProjectEditor()` | For the selected project: *Project Name* field (each change is written to `ProjectName` and saved immediately — no validation, no file rename) and *Delete Project* with a confirmation dialog. |

Private behaviour worth knowing:
- *Create new project*: validates (non-whitespace, not an existing `ProjectName`
  case-insensitively), then `CreateOrLoadAsset<ProjectData>(Projects/{name}, name)`, sets
  `ProjectName` and a **new empty** `Tasks` list (if a `{name}.asset` file already existed, its
  task list is replaced), selects it, saves and reloads.
- *Delete Project*: deletes every task asset in `Tasks` (by its real path, wherever it is), the
  project asset and — since 1.1.0 — the folder that contains the project asset if it is inside
  `Assets/TaskManagement/Projects/` (1.0.0 deleted `Projects/{ProjectName}` by name). Then
  `SaveAssets`, `Refresh`, reload; selection moves to the previous project.
- UI state (name field, selected index) lives only in the instance.

## TaskController

`public sealed class TaskController` — IMGUI controller for tasks of `ProjectController.ProjectData`.

| Member | Behaviour |
|---|---|
| `bool IsEditingTask { get; }` | `true` after *Edit* was clicked on a task, until *Save Changes* / *Cancel*. The window draws the edit section instead of the add section while it is `true`. |
| `void DrawSortToolbar()` | *Sort by* enum popup (`SortOption`, default `None`) and ↑/↓ toggle (default ascending). |
| `void DrawTaskList(ProjectController projectController, ref Vector2 scroll)` | Nothing if no project is selected; info box "No tasks in this project yet." if empty; otherwise a scroll view of task cards (fields, remaining time, *Edit*, *Delete*). Since 1.1.0 skips missing entries and a `null` list. |
| `void DrawNewTaskSection(ProjectController projectController)` | *Add New Task* form. *Add*: title required ("Task title cannot be empty."), no duplicate title ("A task with this title already exists."), then creates the asset at `Projects/{ProjectName}/Tasks/{Title}.asset`, adds it to `Tasks`, saves, resets the form. Requires a selected project (draw it only when `ProjectData` is not `null`). |
| `void DrawTaskEditSection()` | *Edit Task* form for the task chosen with *Edit*; *Save Changes* copies all fields (no title validation, no file rename) and saves; *Cancel* discards. Draws nothing when no task is being edited. |

- *Delete* on a task card removes it from `Tasks` and deletes its asset immediately (no confirmation).
- *Today* / *+1* / *-1* next to Due Date: today, or the parsed date (today if unparsable) ±1 day, as `yyyy-MM-dd`.

## TaskManagementEditor (window)

`public sealed class TaskManagementEditor : EditorWindow`

- Menu: `[MenuItem("Tools/Task Management Editor")]` (private `ShowWindow`): title
  "Task Management Editor", `minSize` 960×540, `maxSize` 1920×1080.
- Open from code: `EditorApplication.ExecuteMenuItem("Tools/Task Management Editor")` or
  `EditorWindow.GetWindow<TaskManagementEditor>()` (the latter skips the title/size setup).
- `OnEnable` → `LoadProjects()`. `OnGUI` order: creation prompt (returns early when there are
  no projects) → project selector → project editor → sort toolbar → task list → add **or** edit section.
- Refresh after creating projects from code: close and reopen the window, e.g.
  ```csharp
  if (EditorWindow.HasOpenInstances<TaskManagementEditor>())
      EditorWindow.GetWindow<TaskManagementEditor>().Close();
  EditorApplication.ExecuteMenuItem("Tools/Task Management Editor");
  ```

## Dates and remaining time

Window logic (private, reimplement if you need it):

```csharp
const string DateFormat = "yyyy-MM-dd";
// remaining time text
if (string.IsNullOrEmpty(dueDate)) return string.Empty;
if (!DateTime.TryParse(dueDate, out DateTime due)) return "Invalid date format";
int days = (due - DateTime.Now.Date).Days;
// > 0 → "{days} day(s) left", 0 → "Due today", < 0 → "{|days|} day(s) overdue"
```

- Parsing uses the **current culture**; `yyyy-MM-dd` is parsed reliably, `03/04/2026` is not.
- A time part (`2026-12-20 18:00`) shifts the result (`.Days` truncates); store date only.
- Write dates with `DateTime.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture)`; parse in
  your code with `DateTime.TryParseExact(s, "yyyy-MM-dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out var d)`.
- "Overdue" is computed against the Editor machine's local date; `Done` tasks still show
  overdue text (the window does not look at `Status`). Filter `Status != Done` in reports.

## Sorting

`SortTasks` (private) returns a sorted copy; `None` keeps list order. Ascending/descending by:

| Option | Key | Notes |
|---|---|---|
| `Assignee` | `Assignee` string | Default string comparer (culture); `null`/empty first ascending. |
| `Priority` | enum value | `Low < Normal < High`; "High first" = descending. |
| `Status` | enum value | `ToDo < InProgress < Done`. |
| `RemainingTime` | `DueDate` **string** | Chronological only for `yyyy-MM-dd`; empty dates first ascending. |

`OrderBy` is stable: equal keys keep list (creation) order.

## Validation and dialogs

| Dialog title | Message | When |
|---|---|---|
| Invalid Project Name | Project name cannot be empty. | Create with empty/whitespace name |
| Duplicate Project | A project named '{name}' already exists. | Create with an existing `ProjectName` (case-insensitive) |
| Delete Project | Are you sure you want to delete the project '{name}'? This will also delete all its tasks. | *Delete Project* |
| Error | Task title cannot be empty. | *Add* with empty/whitespace title |
| Duplicate Task | A task with this title already exists. | *Add* with a title already in the project (case-insensitive since 1.1.0) |

Not validated: renaming a project (empty or duplicate names allowed), editing a task title
(duplicates allowed), invalid file-name characters, date format.

## Renaming and file names

- Project rename → only `ProjectName`. New tasks go to `Projects/{NewName}/Tasks/` (a new
  folder); existing files stay. To keep things tidy from code, rename with
  `AssetDatabase.MoveAsset(oldFolder, newFolder)` / `AssetDatabase.RenameAsset(path, newName)` too.
- Task title edit → only `Title`. The old `{OldTitle}.asset` file name stays; a later task named
  `OldTitle` would make `CreateOrLoadAsset` load that file (the renamed task) and overwrite it.
- Creating a project with the **old** name of a renamed project: the name check passes (it
  compares `ProjectName`), `CreateOrLoadAsset` loads the renamed project's asset, renames it back
  and replaces its `Tasks` with an empty list (its task assets stay on disk but are no longer
  linked). Check for the file before creating, as `TaskStore` does.
- Find a task's file with `AssetDatabase.GetAssetPath(task)`; never rebuild it from the title.

## Saving, dirtiness and undo

- Code changes to `ProjectData`/`TaskData` fields must be followed by
  `EditorUtility.SetDirty(asset)` and eventually `AssetDatabase.SaveAssets()`; otherwise they
  stay in memory only.
- `Undo.RecordObject(asset, "Change Task")` before the change makes it undoable (and marks it dirty).
- Bulk changes: mark every changed asset dirty and call `AssetDatabase.SaveAssets()` **once** at
  the end instead of after each asset. Don't wrap `CreateOrLoadAsset` in
  `AssetDatabase.StartAssetEditing()`/`StopAssetEditing()`: it relies on loading assets by path
  right after creating them.
- The window saves on every rename keystroke and on every add/edit/delete.

## Extending without editing the package

Typical project-side additions (all Editor code):
- A static "store" class that finds/creates projects and tasks safely (unique file names,
  case-insensitive duplicates, `SetDirty`) — `templates/TaskStore.cs.txt`.
- Menu items (`[MenuItem("Tools/{Game}/Tasks/...")]`) for seeding, importing and bulk edits.
- Reports (Markdown/CSV/JSON) and build checks (`IPreprocessBuildWithReport`).
- Your own `EditorWindow` that reuses `ProjectController`/`TaskController` (all draw methods are
  public) and adds filters or extra buttons — `templates/TaskWindow.cs.txt`.
- New task fields (tags, estimate, links): keep them in your own `ScriptableObject` keyed by the
  task asset GUID (`AssetDatabase.AssetPathToGUID`), instead of changing `TaskData`.

## Testing

- EditMode only (Editor assembly). Test asmdef: `references` `TaskManagement.Editor`,
  `UnityEngine.TestRunner`, `UnityEditor.TestRunner` (by name or GUID), `includePlatforms: ["Editor"]`,
  `overrideReferences: true` + `nunit.framework.dll`, `defineConstraints: ["UNITY_INCLUDE_TESTS"]`.
- In-memory data: `ScriptableObject.CreateInstance<TaskData>()`; `Object.DestroyImmediate` in `[TearDown]`.
- Asset tests: own root folder (not `Assets/TaskManagement/Projects/`), delete it with
  `AssetDatabase.DeleteAsset(root)` in `[TearDown]` so no `.meta` files or stale database entries stay behind.
- Don't instantiate `TaskManagementEditor` in tests; its logic is private/IMGUI. Test your store,
  importers and reports.
