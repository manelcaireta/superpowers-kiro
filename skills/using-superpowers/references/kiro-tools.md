# Kiro Tool Mapping

Skills speak in actions ("invoke a skill", "dispatch a subagent", "create a todo", "read a file"). On Kiro these resolve to the tools below.

| Action skills request | Kiro equivalent |
| --- | --- |
| Invoke a skill | `load_resource` with the skill's exact ID from the catalogue. For skills installed from this plugin the ID looks like `plugin::superpowers::skill::<name>` (for example `...::skill::brainstorming`). Load the skill before acting on it. |
| Read a file | `read_file` (use `read_code` for large source files) |
| Create a file | `fs_write` (`fs_append` to add to an existing file) |
| Edit a file | `str_replace` (read the file first) |
| Delete a file | `delete_file` |
| Run a shell command | `execute_pwsh` (PowerShell on Windows). Use `control_pwsh_process` for long-running servers and watchers. |
| Search file contents | `grep_search` |
| Find files by name | `file_search`, `list_directory` |
| Fetch a URL | `web_fetch` |
| Web search | `remote_web_search` |
| Dispatch a subagent (`Subagent (general-purpose):` template) | `invoke_sub_agent` with `name: "general-task-execution"` and the template text as `prompt` |
| Dispatch a read-only investigation subagent | `invoke_sub_agent` with `name: "context-gatherer"` |
| Dispatch a code-review subagent | `invoke_sub_agent` with `name: "semantic_reviewer"` |
| Task tracking ("create a todo", "mark complete") | Track tasks in the plan file or a Markdown checklist. In a Kiro Spec session, use the spec's `tasks.md`. |
| Update session status | `update_session_information` |

## Skills

Kiro lists installed skills and loads one through `load_resource`. Use that, not a manual file read. If a skill ID is not in the catalogue, read its `SKILL.md` with `read_file`; that is the fallback and does not break the "never read skill files manually" rule.

## Subagents

Subagents are available in Autopilot mode only. In Supervised mode, or if `invoke_sub_agent` is unavailable, do not fabricate `Task` calls. Route `subagent-driven-development` to `executing-plans` and do the work in the current session. Parallel dispatch means issuing several `invoke_sub_agent` calls in the same tool-call block.

## Task lists

Kiro has no standalone todo tool. Older Superpowers docs may refer to `TodoWrite`; treat that as the task-tracking action above.

## Hooks and steering

Kiro hooks live in `.kiro/hooks/` and are created with the `createHook` tool. Steering lives in `.kiro/steering/`. Treat user steering files like `AGENTS.md`: user instructions take precedence over skills.
