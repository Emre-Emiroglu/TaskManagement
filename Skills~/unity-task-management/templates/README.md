# Templates

Starting points for Editor code that works with TaskManagement. Replace the placeholders,
rename each file to `{ClassName}.cs` (e.g. `TaskStore.cs.txt` → `TaskStore.cs`), and put it in
**Editor code**: a folder named `Editor`, or a folder with an Editor-only asmdef that references
`TaskManagement.Editor`. Match the project's namespace and menu root.

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAMESPACE__` | The project's Editor namespace (match neighbouring files) | `MyGame.Editor` |
| `__MENU__` | Menu root under *Tools* | `MyGame` |
| `__PROJECT__` | Task project name (becomes a folder name: no `/ \ : * ? " < > \|`) | `Vertical Slice` |
| `__PROJECT_ID__` | Same project as a PascalCase identifier | `VerticalSlice` |
| `__REPORT_PATH__` | Report file, relative to the Unity project folder; keep it outside `Assets/` | `TaskReport.md` |
| `__WINDOW__` | Window class name | `MyTasksWindow` |
| `__TITLE__` | Window title and menu item name | `My Tasks` |

| File | Becomes | Notes |
|---|---|---|
| `TaskStore.cs.txt` | `TaskStore` (static) | Required by the others. Finds/creates projects and tasks like the window, with unique file names, duplicate checks, `SetDirty`, date helpers and window refresh. |
| `TaskMenu.cs.txt` | `{ProjectId}TaskMenu` (static) | *Tools → {Menu} → Tasks*: open window, seed a backlog, log overdue tasks, remove missing references. |
| `TaskReport.cs.txt` | `TaskReport` (static) | *Export Task Report* → Markdown table per project. |
| `TaskWindow.cs.txt` | `{Window}` (`EditorWindow`) | "My Tasks" view reusing `ProjectController`, filtered by assignee, with status buttons and undo. |

Remember to tell the user the editor steps: let scripts compile, run the menu item, reopen
*Tools → Task Management Editor* if a project was created, and commit
`Assets/TaskManagement/Projects/` (with `.meta` files).
