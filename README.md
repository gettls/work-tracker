# Work Tracker

Work Tracker keeps a local Markdown history for each project. Ask your agent to record the work in the conversation where it happened. It uses the evidence you provide, such as code changes, emails, meeting notes, and photos, to capture what you did and what changed as a result. If you return to a project months later, new entries go in the same folder.

## Use with any local agent

If your agent can read and write local files, give it the absolute path to the [skill instructions](skills/work-tracker/SKILL.md). Replace both paths in this prompt and choose your preferred record language:

> Read `/path/to/work-tracker/skills/work-tracker/SKILL.md` and follow its instructions to record the work we just finished. Save the entry under `/path/to/work-history` and use English as my default record language.

Point each agent to the **same history folder** to reuse your projects, retrospectives, and language preference. If an agent can only access its workspace, keep both the instructions and the history folder within reach. For tools with native skill support, link or copy `skills/work-tracker/` into the tool's skills directory and use its usual invocation syntax.

## Use with Codex

On macOS or Linux, clone this repository and run the following once from its root:

```sh
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
ln -s "$PWD/skills/work-tracker" "$skills_dir/work-tracker"
```

Start a new conversation and try `$work-tracker Record the work we just finished.`

| Task | Example prompt |
| --- | --- |
| Log follow-up work | `$work-tracker Record today's fix in last month's payments project, including how we verified it.` |
| Log work from email | `$work-tracker Record the date confirmed in this email and the tasks I still need to do.` |
| Close a project | `$work-tracker Close the payments project and ask me for a short retrospective.` |
| Draft a self-assessment | `$work-tracker Draft my annual self-assessment using my contributions and their impact this year.` |
| Compact older records | `$work-tracker Compact last year's records for the payments project.` |

## Where records are stored

The default history folder is `~/work-history`. To use another folder across sessions, set `WORK_TRACKER_DIR` in the environment where your agent runs. An absolute path in your request takes precedence. The legacy `WORK_LOG_DIR` setting still works when `WORK_TRACKER_DIR` is unset.

```text
~/work-history/
├── preferences.md       # Created when you choose a default record language
└── payments/
    ├── project.md       # Project identifiers and status
    ├── log/2026-11.md   # Work, verification, impact, and follow-up tasks
    ├── retro.md         # Reflections recorded at project closure
    ├── assets/          # Original attachments you asked to keep
    ├── summary/2025.md  # Annual summary created during compaction
    └── archive/log/     # Original monthly logs linked from the summary
```

Entries include time spent only when you report it or it was measured. If the impact becomes clear later, the agent can add the date and supporting evidence to the original entry.
