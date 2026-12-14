# TaskManagement
TaskManagement is a ScriptableObject-based task management tool designed to run entirely inside the Unity Editor. TaskManagement helps developers plan projects, organize tasks, and track progress directly within Unity. 100% editor-side, with no runtime dependencies. The package stores projects and tasks as ScriptableObject assets under Assets/TaskManagement/Projects/.

## Features
* Create / rename / delete projects from the Editor UI.
* Create / edit / delete tasks (ScriptableObject assets) grouped under projects.
* Task fields: Title, Description, Status, Priority, Category, Assignee, Due Date.
* Remaining time calculation for tasks (human readable).
* Sort tasks by Assignee, Priority, Status, Due date (Remaining time; sorted by the due date text, so use the `yyyy-MM-dd` format).
* Small, focused, modular controllers (`ProjectController`, `TaskController`) and Editor window (`TaskManagementEditor`).
* Unit tests (EditMode) included for the data assets and `EditorAssetUtility` (create, load and delete project and task assets, edit fields, priority ordering) — the window controllers are not covered.
* AI Agent Skill: A Claude skill (`Skills~/unity-task-management`) that teaches AI coding assistants how to use the window and write Editor scripts that create, query and update projects and tasks (see [Using with AI assistants](#using-with-ai-assistants-claude-skill)).

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/TaskManagement.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/TaskManagement.git#TaskManagement-1.1.0`.

Or download the `.unitypackage` from the [Releases](https://github.com/Emre-Emiroglu/TaskManagement/releases) page and import it via *Assets → Import Package → Custom Package…* (it installs into `Assets/TaskManagement/`).

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/TaskManagement.git
```
This project is developed using Unity version 6000.2.6f2.

TaskManagement is Editor-only: its assembly (`TaskManagement.Editor`) is compiled for the Editor platform only, so it can be used from Editor scripts (an `Editor` folder or an Editor-only assembly definition that references `TaskManagement.Editor`) but not from game/runtime code.

## Usage
* After importing the package / cloning, open Unity and let scripts compile.
* Open the editor window from the menu: Tools → Task Management Editor
* If there are no projects yet, you'll see a creation prompt. Enter a project name and click Create new project.
* With a project selected:
  * Use the Add New Task section to create tasks.
  * Click Edit on a task to modify fields.
  * Click Delete to remove a task.
  * Use the sort toolbar to change ordering (Assignee, Priority, Status, Remaining time).
* Renaming a project or editing a task title changes only the name stored in the asset; the asset file and folder keep their original names.
* Enter due dates as `yyyy-MM-dd` (the *Today*, *+1* and *-1* buttons use this format).

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-task-management/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to use the
Task Management Editor and how to write Editor scripts that create, import, query and update projects and tasks the
same way the window does (seeding a backlog, CSV import, TODO comments, overdue reports, build checks, custom windows).
(The `~` suffix makes Unity ignore the folder, so it adds nothing to your project.)

The skill contains:
- `SKILL.md` – rules (Editor-only assembly, asset layout, saving, renaming pitfalls, due dates), workflow, quick reference and troubleshooting
- `references/api.md` – every type and member, asset layout, dialogs, date and sorting behaviour, saving and testing
- `references/examples.md` – complete examples (vertical slice backlog, CSV import, TODO comments, overdue reminder, bulk edits with undo, release-blocker build check, renaming a project with its folder, tests)
- `templates/` – starting points for a task store helper, menu commands, a Markdown report and a "My Tasks" window

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.taskmanagement/Skills~/unity-task-management .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.taskmanagement@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-task-management` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-task-management` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Create a vertical slice backlog for my platformer"*, *"Import Backlog.csv as tasks"*,
*"Show me every overdue task assigned to Alex"* or *"Fail release builds while there are open release blockers"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.
