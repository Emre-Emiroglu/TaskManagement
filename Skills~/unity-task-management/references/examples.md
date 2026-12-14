# TaskManagement examples

Complete, copy-ready Editor examples (package 1.1.0+). All code is **Editor code**: put it in a
folder named `Editor`, or in an Editor-only asmdef that references `TaskManagement.Editor`
(see `api.md#assembly-and-where-code-can-live`). The examples use the `TaskStore` helper from
`templates/TaskStore.cs.txt` (namespace `MyGame.Editor`) — add it first. Each example lists the
**editor steps** that cannot be done from code; always pass these on to the user.

## Contents
- [0. Editor assembly setup](#0-editor-assembly-setup)
- [1. Seed a vertical slice backlog](#1-seed-a-vertical-slice-backlog)
- [2. Import tasks from a CSV (design spreadsheet)](#2-import-tasks-from-a-csv-design-spreadsheet)
- [3. Turn TODO comments into tasks](#3-turn-todo-comments-into-tasks)
- [4. Daily overdue reminder when the Editor opens](#4-daily-overdue-reminder-when-the-editor-opens)
- [5. Bulk edits with undo (reassign, close a milestone)](#5-bulk-edits-with-undo-reassign-close-a-milestone)
- [6. Warn or fail builds with open release blockers](#6-warn-or-fail-builds-with-open-release-blockers)
- [7. Rename a project together with its folder](#7-rename-a-project-together-with-its-folder)
- [8. Tests](#8-tests)

## 0. Editor assembly setup

If the project uses asmdefs (e.g. `Assets/Scripts/Editor/MyGame.Editor.asmdef`, like the
owner's `CoreGameTemplate.Editor`), add the package assembly to it:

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

No asmdefs → any `Assets/**/Editor/` folder works without changes.

## 1. Seed a vertical slice backlog

Creates the project "Vertical Slice" with the tasks of a small action game milestone. Running it
again only adds missing tasks.

Editor steps:
1. Let scripts compile, then *Tools → MyGame → Tasks → Seed Vertical Slice Backlog*.
2. The Task Management Editor opens (reopens) with the new project selected in *Active Project*
   (select it if another project is shown).
3. Commit `Assets/TaskManagement/Projects/Vertical Slice/` with its `.meta` files.

```csharp
// VerticalSliceBacklog.cs
using System;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    public static class VerticalSliceBacklog
    {
        #region Constants
        private const string ProjectName = "Vertical Slice";
        #endregion

        #region StaticReadonlyFields
        private static readonly (string Title, string Description, TaskPriority Priority, string Category, string Assignee, int DueInDays)[] Backlog =
        {
            ("Player movement", "Run, jump, coyote time, jump buffering.", TaskPriority.High, "Gameplay", "Alex", 3),
            ("Melee combat", "3-hit combo, hit-stop, knockback.", TaskPriority.High, "Gameplay", "Alex", 7),
            ("Enemy: Slime", "Patrol, chase, contact damage.", TaskPriority.Normal, "AI", "Sam", 8),
            ("Health & death", "HUD hearts, respawn at checkpoint.", TaskPriority.High, "Gameplay", "Sam", 6),
            ("Level 1 greybox", "Tutorial level, 3 checkpoints.", TaskPriority.Normal, "Level Design", "Kim", 10),
            ("Main menu", "Play, settings, quit.", TaskPriority.Low, "UI", "Kim", 12),
            ("Hit and jump SFX", "Placeholder sounds.", TaskPriority.Low, "Audio", "", 14)
        };
        #endregion

        #region MenuItems
        [MenuItem("Tools/MyGame/Tasks/Seed Vertical Slice Backlog")]
        private static void Seed()
        {
            ProjectData project = TaskStore.GetOrCreateProject(ProjectName);

            int added = 0;

            foreach (var item in Backlog)
            {
                if (TaskStore.FindTask(project, item.Title))
                    continue;

                TaskStore.AddTask(project, item.Title, item.Description, TaskStatus.ToDo, item.Priority,
                    item.Category, item.Assignee, DateTime.Today.AddDays(item.DueInDays), save: false);

                added++;
            }

            TaskStore.Save(project);
            TaskStore.RefreshWindow();

            Debug.Log($"[Tasks] '{ProjectName}': {added} task(s) added, {Backlog.Length - added} already existed.");
        }
        #endregion
    }
}
```

## 2. Import tasks from a CSV (design spreadsheet)

The designer exports a sheet as CSV (`Title,Description,Priority,Category,Assignee,Due`, due as
`yyyy-MM-dd`). Select the `.csv` in the Project window (Unity imports it as a `TextAsset`) and run
the menu item. Existing titles are updated instead of duplicated.

Editor steps:
1. Put the file under `Assets/` (e.g. `Assets/Design/Backlog.csv`) and select it.
2. *Tools → MyGame → Tasks → Import Selected CSV* (enabled only while a `TextAsset` is selected).
   The project name is the file name (`Backlog`); it is created if needed.
3. The Task Management Editor reopens automatically so a new project shows up.

```csharp
// CsvTaskImporter.cs
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.Text;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    public static class CsvTaskImporter
    {
        #region MenuItems
        [MenuItem("Tools/MyGame/Tasks/Import Selected CSV", true)]
        private static bool CanImport() => Selection.activeObject is TextAsset;

        [MenuItem("Tools/MyGame/Tasks/Import Selected CSV")]
        private static void Import()
        {
            TextAsset csv = (TextAsset)Selection.activeObject;

            ProjectData project = TaskStore.GetOrCreateProject(csv.name);

            int added = 0, updated = 0;

            foreach (string[] row in ParseRows(csv.text).Skip(1))
            {
                if (row.Length < 6 || string.IsNullOrWhiteSpace(row[0]))
                    continue;

                TaskPriority priority = Enum.TryParse(row[2].Trim(), true, out TaskPriority parsed) ? parsed : TaskPriority.Normal;
                DateTime? due = DateTime.TryParseExact(row[5].Trim(), TaskStore.DateFormat, CultureInfo.InvariantCulture,
                    DateTimeStyles.None, out DateTime date) ? date : null;

                TaskData task = TaskStore.FindTask(project, row[0]);

                if (!task)
                {
                    TaskStore.AddTask(project, row[0], row[1], TaskStatus.ToDo, priority, row[3].Trim(), row[4].Trim(),
                        due, save: false);

                    added++;

                    continue;
                }

                Undo.RecordObject(task, "Import Tasks");

                task.Description = row[1];
                task.Priority = priority;
                task.Category = row[3].Trim();
                task.Assignee = row[4].Trim();
                task.DueDate = due.HasValue ? TaskStore.ToDueDate(due.Value) : string.Empty;

                EditorUtility.SetDirty(task);

                updated++;
            }

            TaskStore.Save(project);
            TaskStore.RefreshWindow();

            Debug.Log($"[Tasks] Imported '{csv.name}': {added} added, {updated} updated.");
        }
        #endregion

        #region Executes
        /// <summary>
        /// Minimal RFC 4180 parser: commas, quoted fields, "" escapes, CRLF/LF line breaks.
        /// </summary>
        private static IEnumerable<string[]> ParseRows(string text)
        {
            List<string> fields = new();
            StringBuilder field = new();
            bool quoted = false;

            for (int i = 0; i < text.Length; i++)
            {
                char c = text[i];

                if (quoted)
                {
                    if (c == '"' && i + 1 < text.Length && text[i + 1] == '"') { field.Append('"'); i++; }
                    else if (c == '"') quoted = false;
                    else field.Append(c);

                    continue;
                }

                switch (c)
                {
                    case '"': quoted = true; break;
                    case ',': fields.Add(field.ToString()); field.Clear(); break;
                    case '\r': break;
                    case '\n':
                        fields.Add(field.ToString()); field.Clear();
                        yield return fields.ToArray();
                        fields.Clear();
                        break;
                    default: field.Append(c); break;
                }
            }

            if (field.Length > 0 || fields.Count > 0)
            {
                fields.Add(field.ToString());
                yield return fields.ToArray();
            }
        }
        #endregion
    }
}
```

Sample `Backlog.csv`:

```
Title,Description,Priority,Category,Assignee,Due
Boss: Stone Golem,"3 phases, ground slam",High,AI,Sam,2026-12-28
Pause menu,Resume / settings / quit,Normal,UI,Kim,2026-12-22
"Fix: player stuck on slopes",Repro in Level 1,High,Bug,Alex,2026-12-18
```

## 3. Turn TODO comments into tasks

Scans `Assets/Scripts` for `// TODO:` comments and creates one task per comment in a
"Code TODOs" project, with the file and line in the description. Uses the file+line as part of
the title so the same comment is not imported twice.

Editor steps: *Tools → MyGame → Tasks → Import TODO Comments*. Re-run after code changes; tasks of
removed comments are not deleted automatically (close them in the window).

```csharp
// TodoCommentImporter.cs
using System.IO;
using System.Text.RegularExpressions;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    public static class TodoCommentImporter
    {
        #region Constants
        private const string ProjectName = "Code TODOs";
        private const string ScriptsRoot = "Assets/Scripts";
        #endregion

        #region StaticReadonlyFields
        private static readonly Regex TodoRegex = new(@"//\s*(TODO|FIXME)\s*:?\s*(.+)$", RegexOptions.IgnoreCase);
        #endregion

        #region MenuItems
        [MenuItem("Tools/MyGame/Tasks/Import TODO Comments")]
        private static void Import()
        {
            if (!Directory.Exists(ScriptsRoot))
            {
                Debug.LogWarning($"[Tasks] '{ScriptsRoot}' not found.");

                return;
            }

            ProjectData project = TaskStore.GetOrCreateProject(ProjectName);

            int added = 0;

            foreach (string file in Directory.GetFiles(ScriptsRoot, "*.cs", SearchOption.AllDirectories))
            {
                string[] lines = File.ReadAllLines(file);

                for (int i = 0; i < lines.Length; i++)
                {
                    Match match = TodoRegex.Match(lines[i]);

                    if (!match.Success)
                        continue;

                    string location = $"{Path.GetFileName(file)}:{i + 1}";
                    string title = $"{match.Groups[2].Value.Trim()} ({location})";

                    if (TaskStore.FindTask(project, title))
                        continue;

                    bool isFixMe = match.Groups[1].Value.ToUpperInvariant() == "FIXME";

                    TaskStore.AddTask(project, title, file.Replace('\\', '/') + $" line {i + 1}", TaskStatus.ToDo,
                        isFixMe ? TaskPriority.High : TaskPriority.Normal, isFixMe ? "Bug" : "Code", save: false);

                    added++;
                }
            }

            TaskStore.Save(project);
            TaskStore.RefreshWindow();

            Debug.Log($"[Tasks] {added} TODO task(s) added to '{ProjectName}'.");
        }
        #endregion
    }
}
```

Titles may contain `:` and `(`; `TaskStore.AddTask` turns them into a safe file name, the
`Title` keeps the original text.

## 4. Daily overdue reminder when the Editor opens

Logs overdue and due-today tasks of one assignee once per Editor session. The assignee is
stored in `EditorPrefs` (per user, not committed).

Editor steps: change `DefaultAssignee` (or store each developer's name with
`EditorPrefs.SetString("MyGame.Tasks.Assignee", "...")`, e.g. from the menu item below), let
scripts compile; the reminder appears in the Console after the next Editor launch, or on demand via
*Tools → MyGame → Tasks → Show My Due Tasks*.

```csharp
// OverdueReminder.cs
using System.Linq;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    [InitializeOnLoad]
    public static class OverdueReminder
    {
        #region Constants
        private const string AssigneeKey = "MyGame.Tasks.Assignee";
        private const string ShownKey = "MyGame.Tasks.ReminderShown";
        private const string DefaultAssignee = "Alex";
        #endregion

        #region Constructor
        static OverdueReminder() => EditorApplication.delayCall += ShowOncePerSession;
        #endregion

        #region MenuItems
        [MenuItem("Tools/MyGame/Tasks/Use \"Alex\" As My Name")]
        private static void UseDefaultName() => EditorPrefs.SetString(AssigneeKey, DefaultAssignee);

        [MenuItem("Tools/MyGame/Tasks/Show My Due Tasks")]
        private static void Show()
        {
            string me = EditorPrefs.GetString(AssigneeKey, DefaultAssignee);

            var due = TaskStore.AllTasks()
                .Where(entry => entry.Task.Status != TaskStatus.Done)
                .Where(entry => string.Equals(entry.Task.Assignee, me, System.StringComparison.OrdinalIgnoreCase))
                .Select(entry => (entry.Project, entry.Task, Days: TaskStore.GetRemainingDays(entry.Task)))
                .Where(entry => entry.Days <= 0)
                .OrderBy(entry => entry.Days)
                .ToList();

            foreach ((ProjectData project, TaskData task, int? days) in due)
                Debug.LogWarning(days == 0
                    ? $"[Tasks] Due today: '{task.Title}' ({project.ProjectName})"
                    : $"[Tasks] {-days} day(s) overdue: '{task.Title}' ({project.ProjectName})", task);

            if (due.Count == 0)
                Debug.Log($"[Tasks] Nothing due for {me}.");
        }
        #endregion

        #region Executes
        private static void ShowOncePerSession()
        {
            if (SessionState.GetBool(ShownKey, false))
                return;

            SessionState.SetBool(ShownKey, true);

            Show();
        }
        #endregion
    }
}
```

`SessionState` survives domain reloads but not an Editor restart, so the reminder appears once
per Editor launch instead of after every script compile.

## 5. Bulk edits with undo (reassign, close a milestone)

Reassign every unfinished task of one person (someone left the team) and close a milestone by
marking its `Category` done. Both are undoable with *Edit → Undo*.

```csharp
// TaskBulkEdits.cs
using System.Linq;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    public static class TaskBulkEdits
    {
        #region Executes
        /// <summary>
        /// Moves every unfinished task of <paramref name="from"/> to <paramref name="to"/>. Returns the count.
        /// </summary>
        public static int Reassign(string from, string to)
        {
            TaskData[] tasks = TaskStore.AllTasks().Select(entry => entry.Task)
                .Where(task => task.Status != TaskStatus.Done)
                .Where(task => string.Equals(task.Assignee, from, System.StringComparison.OrdinalIgnoreCase))
                .ToArray();

            if (tasks.Length == 0)
                return 0;

            Undo.RecordObjects(tasks.Cast<Object>().ToArray(), $"Reassign {from} → {to}");

            foreach (TaskData task in tasks)
                task.Assignee = to;

            TaskStore.Save(tasks.Cast<Object>().ToArray());

            return tasks.Length;
        }

        /// <summary>
        /// Marks every task of the category in the project as done. Returns the count.
        /// </summary>
        public static int CompleteCategory(string projectName, string category)
        {
            ProjectData project = TaskStore.FindProject(projectName);

            if (!project)
                return 0;

            TaskData[] tasks = (project.Tasks ?? new()).Where(task => task)
                .Where(task => task.Status != TaskStatus.Done)
                .Where(task => string.Equals(task.Category, category, System.StringComparison.OrdinalIgnoreCase))
                .ToArray();

            if (tasks.Length == 0)
                return 0;

            Undo.RecordObjects(tasks.Cast<Object>().ToArray(), $"Complete {category}");

            foreach (TaskData task in tasks)
                task.Status = TaskStatus.Done;

            TaskStore.Save(tasks.Cast<Object>().ToArray());

            return tasks.Length;
        }
        #endregion

        #region MenuItems
        [MenuItem("Tools/MyGame/Tasks/Reassign Sam's Tasks To Kim")]
        private static void ReassignSam() => Debug.Log($"[Tasks] Reassigned {Reassign("Sam", "Kim")} task(s).");

        [MenuItem("Tools/MyGame/Tasks/Complete Vertical Slice UI")]
        private static void CompleteUi() =>
            Debug.Log($"[Tasks] Completed {CompleteCategory("Vertical Slice", "UI")} task(s).");
        #endregion
    }
}
```

Ask the user before destructive bulk operations (deleting tasks, closing a whole project).

## 6. Warn or fail builds with open release blockers

Before every player build, lists unfinished `High` priority tasks in the category
`Release Blocker`; release builds (non-development) fail, development builds only warn.

Editor steps: none — the class is picked up automatically. Tag blocking tasks with the category
`Release Blocker` and priority `High` in the window.

```csharp
// ReleaseBlockerBuildCheck.cs
using System.Linq;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEditor.Build;
using UnityEditor.Build.Reporting;
using UnityEngine;

namespace MyGame.Editor
{
    public sealed class ReleaseBlockerBuildCheck : IPreprocessBuildWithReport
    {
        #region Constants
        private const string BlockerCategory = "Release Blocker";
        #endregion

        #region Getters
        public int callbackOrder => 0;
        #endregion

        #region Executes
        public void OnPreprocessBuild(BuildReport report)
        {
            var blockers = TaskStore.AllTasks()
                .Where(entry => entry.Task.Status != TaskStatus.Done && entry.Task.Priority == TaskPriority.High)
                .Where(entry => string.Equals(entry.Task.Category, BlockerCategory, System.StringComparison.OrdinalIgnoreCase))
                .Select(entry => $"- {entry.Project.ProjectName}: {entry.Task.Title} ({entry.Task.Assignee})")
                .ToList();

            if (blockers.Count == 0)
                return;

            string message = $"{blockers.Count} open release blocker(s):\n{string.Join("\n", blockers)}";

            bool isDevelopment = (report.summary.options & BuildOptions.Development) != 0;

            if (isDevelopment)
                Debug.LogWarning($"[Tasks] {message}");
            else
                throw new BuildFailedException(message);
        }
        #endregion
    }
}
```

## 7. Rename a project together with its folder

The window's rename changes only `ProjectName`; the folder and asset keep the old name, and new
tasks go to a new folder. This command renames all three so they stay aligned.

Editor steps: select the project asset (`{Name}.asset`) in the Project window, then
*Tools → MyGame → Tasks → Rename Selected Project To "Alpha"*. The fixed name keeps the example
short; in a real tool call `ProjectRenamer.Rename(project, newName)` from your own window or dialog.

```csharp
// ProjectRenamer.cs
using System.IO;
using TaskManagement.Editor.Controllers;
using TaskManagement.Editor.Data;
using UnityEditor;
using UnityEngine;

namespace MyGame.Editor
{
    public static class ProjectRenamer
    {
        #region Executes
        /// <summary>
        /// Renames the project, its asset file and its folder (when it is inside the TaskManagement projects folder).
        /// Returns false and logs the reason when the rename is not possible.
        /// </summary>
        public static bool Rename(ProjectData project, string newName)
        {
            newName = newName?.Trim();

            if (!project || string.IsNullOrEmpty(newName) || TaskStore.ToFileName(newName) != newName)
            {
                Debug.LogError($"[Tasks] '{newName}' is not a valid project name.");

                return false;
            }

            ProjectData other = TaskStore.FindProject(newName);

            if (other && other != project)
            {
                Debug.LogError($"[Tasks] A project named '{newName}' already exists.");

                return false;
            }

            string assetPath = AssetDatabase.GetAssetPath(project);
            string folder = Path.GetDirectoryName(assetPath)?.Replace('\\', '/');
            string newFolder = $"{ProjectController.TaskManagementProjectsPath}{newName}";

            if (folder != null && folder.StartsWith(ProjectController.TaskManagementProjectsPath) && folder != newFolder)
            {
                if (AssetDatabase.IsValidFolder(newFolder))
                {
                    Debug.LogError($"[Tasks] Folder '{newFolder}' already exists.");

                    return false;
                }

                string error = AssetDatabase.MoveAsset(folder, newFolder);

                if (!string.IsNullOrEmpty(error))
                {
                    Debug.LogError($"[Tasks] {error}");

                    return false;
                }

                assetPath = AssetDatabase.GetAssetPath(project);
            }

            if (Path.GetFileNameWithoutExtension(assetPath) != newName)
            {
                string error = AssetDatabase.RenameAsset(assetPath, newName);

                if (!string.IsNullOrEmpty(error))
                {
                    Debug.LogError($"[Tasks] {error}");

                    return false;
                }
            }

            project.ProjectName = newName;

            TaskStore.Save(project);
            TaskStore.RefreshWindow();

            return true;
        }
        #endregion

        #region MenuItems
        [MenuItem("Tools/MyGame/Tasks/Rename Selected Project To \"Alpha\"", true)]
        private static bool CanRename() => Selection.activeObject is ProjectData;

        [MenuItem("Tools/MyGame/Tasks/Rename Selected Project To \"Alpha\"")]
        private static void RenameSelected() => Rename((ProjectData)Selection.activeObject, "Alpha");
        #endregion
    }
}
```

`AssetDatabase.MoveAsset` / `RenameAsset` keep GUIDs, so `ProjectData.Tasks` references stay valid.

## 8. Tests

EditMode tests for the project's own TaskManagement code (here `TaskStore`). The test asmdef:

```json
{
    "name": "MyGame.Editor.Tests",
    "rootNamespace": "MyGame.Editor.Tests",
    "references": [
        "TaskManagement.Editor",
        "MyGame.Editor",
        "UnityEngine.TestRunner",
        "UnityEditor.TestRunner"
    ],
    "includePlatforms": [
        "Editor"
    ],
    "excludePlatforms": [],
    "allowUnsafeCode": false,
    "overrideReferences": true,
    "precompiledReferences": [
        "nunit.framework.dll"
    ],
    "autoReferenced": false,
    "defineConstraints": [
        "UNITY_INCLUDE_TESTS"
    ],
    "versionDefines": [],
    "noEngineReferences": false
}
```

`TaskStore` writes to `Assets/TaskManagement/Projects/`, so the asset tests use a unique project
name and delete its folder in `[TearDown]`; pure logic is tested on in-memory instances.

```csharp
// TaskStoreTests.cs
using System;
using NUnit.Framework;
using TaskManagement.Editor.Controllers;
using TaskManagement.Editor.Data;
using TaskManagement.Editor.Enums;
using UnityEditor;
using UnityEngine;
using Object = UnityEngine.Object;

namespace MyGame.Editor.Tests
{
    public sealed class TaskStoreTests
    {
        #region Fields
        private string _projectName;
        private TaskData _memoryTask;
        #endregion

        #region Core
        [SetUp]
        public void SetUp()
        {
            _projectName = $"ZzTest{Guid.NewGuid():N}";
            _memoryTask = ScriptableObject.CreateInstance<TaskData>();
        }
        [TearDown]
        public void TearDown()
        {
            Object.DestroyImmediate(_memoryTask);

            AssetDatabase.DeleteAsset($"{ProjectController.TaskManagementProjectsPath}{_projectName}");
        }
        #endregion

        #region Tests
        [Test]
        public void GetOrCreateProject_Creates_Asset_In_Projects_Folder()
        {
            ProjectData project = TaskStore.GetOrCreateProject(_projectName);

            Assert.AreEqual($"{ProjectController.TaskManagementProjectsPath}{_projectName}/{_projectName}.asset",
                AssetDatabase.GetAssetPath(project));
            Assert.AreSame(project, TaskStore.GetOrCreateProject(_projectName.ToLowerInvariant()));
        }
        [Test]
        public void AddTask_Rejects_Duplicate_Titles_Case_Insensitive()
        {
            ProjectData project = TaskStore.GetOrCreateProject(_projectName);

            TaskStore.AddTask(project, "Player jump", priority: TaskPriority.High);

            Assert.Throws<InvalidOperationException>(() => TaskStore.AddTask(project, "PLAYER JUMP"));
            Assert.AreEqual(1, project.Tasks.Count);
        }
        [Test]
        public void AddTask_Does_Not_Reuse_File_Of_A_Renamed_Task()
        {
            ProjectData project = TaskStore.GetOrCreateProject(_projectName);

            TaskData first = TaskStore.AddTask(project, "Boss fight");
            first.Title = "Boss fight v2"; // renamed in the window: file is still "Boss fight.asset"

            TaskData second = TaskStore.AddTask(project, "Boss fight");

            Assert.AreNotSame(first, second);
            Assert.AreEqual("Boss fight v2", first.Title);
            Assert.AreEqual(2, project.Tasks.Count);
        }
        [Test]
        public void AddTask_Uses_Safe_File_Name_And_Keeps_Title()
        {
            ProjectData project = TaskStore.GetOrCreateProject(_projectName);

            TaskData task = TaskStore.AddTask(project, "Fix: slopes / walls?");

            Assert.AreEqual("Fix: slopes / walls?", task.Title);
            StringAssert.EndsWith("/Tasks/Fix_ slopes _ walls_.asset", AssetDatabase.GetAssetPath(task));
        }
        [Test]
        public void RemainingDays_And_Overdue()
        {
            _memoryTask.DueDate = TaskStore.ToDueDate(DateTime.Today.AddDays(-2));

            Assert.AreEqual(-2, TaskStore.GetRemainingDays(_memoryTask));
            Assert.IsTrue(TaskStore.IsOverdue(_memoryTask));

            _memoryTask.Status = TaskStatus.Done;
            Assert.IsFalse(TaskStore.IsOverdue(_memoryTask));

            _memoryTask.DueDate = string.Empty;
            Assert.IsNull(TaskStore.GetRemainingDays(_memoryTask));
        }
        [Test]
        public void RemoveMissingTasks_Removes_Null_Entries()
        {
            ProjectData project = TaskStore.GetOrCreateProject(_projectName);

            TaskData task = TaskStore.AddTask(project, "Temp");
            AssetDatabase.DeleteAsset(AssetDatabase.GetAssetPath(task)); // deleted by hand

            Assert.AreEqual(1, TaskStore.RemoveMissingTasks(project));
            Assert.AreEqual(0, project.Tasks.Count);
        }
        #endregion
    }
}
```

The project names start with `ZzTest` so a stray test project is easy to spot; the window lists
every `ProjectData`, so always delete what tests create.
