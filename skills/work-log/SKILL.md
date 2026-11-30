---
name: work-log
description: Maintain a local Markdown work history when the user asks to log project work (including email, meetings, or photos), close a project, review feedback, draft an annual self-assessment, or compact old records.
---

# Work log

Use the current conversation when the user asks to record work, for example, `$work-log record the fix we just finished`. Use the user's specified absolute directory, then `WORK_LOG_DIR`, then `~/work-history` as the storage root, in that order. Read-only requests create no files.

## Record language

Ask questions and respond in the user's conversation language. For saved prose, honor the language requested for the current entry, otherwise use the default recorded in `<root>/preferences.md`. If neither is available, ask which language to use before writing. The language of a conversation, source email, or screenshot does not establish a preference.

When the user chooses a default, save it as a single “Record language” line in preferences.md, preserving other settings. A one-entry choice applies only to that entry. Apply changes of default to future writes. Preserve existing entries unless the user asks for translation. Use the chosen language for new project descriptions, entries, action items, retrospectives, and summaries. Keep names, identifiers, and links recognizable.

## Find the project

Search the immediate project folders' `project.md` files for names, aliases, repositories, and scope. Include closed and inactive projects. Match the work against the project name, ticket, product area, and, for code work, the Git remote host and repository path with credentials, protocol, and trailing .git removed. A local repository path can help when there is no remote.

In shared repositories, check module paths and scope. Consult recent entries and compacted summaries when a feature or issue could identify the project. Reuse a uniquely matching folder. If several candidates remain, ask about the distinguishing detail. When the evidence supports a new project, choose a short unused folder name and create project.md with its name, one-line scope, status, and known identifiers.

## Record an outcome

Append one bullet per outcome to `<project>/log/YYYY-MM.md` for the work date. Use the local date for current work when no date is supplied. Include duration only when reported or measured. Timestamps and commit intervals are insufficient.

```markdown
# 2026-11
- 11-30 · 45 min · Fixed duplicate charges on payment retries and verified the regression test (#214).
```

Capture what changed. Include a decision reason, verification, remaining action, or issue link when it helps a future reader. Omit transcripts, command output, and empty fields. On repeated requests, add only new facts to the existing entry. File one-off fixes under the original project even after closure. When feature development resumes, mark the project active and preserve its earlier closure date and retrospective.

## Email, meetings, and images

Match non-code work by subject, agenda, collaborating team, or deliverable. Use the open repository as a clue only when related to the work. Read the supplied material first and ask about missing facts together. For sparse input, ask what the user handled, how they handled it, what was decided, and who needs to do what next.

Combine the user's action and confirmed outcome in one bullet. Distinguish proposals and sent requests from confirmed decisions. Put follow-ups beneath the bullet as indented Markdown checkboxes, with owner and due date when known. When the user reports completion, check the original item and refresh its summary if archived.

Inspect attached photos and screenshots. Summarize legible decisions, figures, and actions. Ask about consequential details you cannot read or access. Omit signatures and incidental contact details. If asked to retain an accessible original, copy it under the project's `assets/` using a collision-free name and link it from the entry.

## Annual self-assessment

Use the requested year's current and archived logs to identify representative achievements, and retrospectives to identify improvements. Use summaries to locate evidence. Count each outcome once. Draft each achievement around the user's role, action, and verified change, citing the project, date, and original entry. Ask about unclear individual contributions to team outcomes. Support metrics and impact with evidence. Put unfinished work under future plans. Return a draft in the conversation by default.

## Closure and feedback

On closure, mark project.md closed and record the date. If no reflection was supplied, ask once what went well, what was disappointing, or what the user would change next time. One or two sentences suffice. Save only the user's reflection under the closure date in `retro.md`. Skipping the reflection leaves the project closed. Add a later response to the corresponding closure.

For feedback, review each project's retro.md within the requested period. Group recurring concerns and attempts to improve, distinguishing recurring themes from single observations. Cite project, date, and source. Identify suggested actions as suggestions. For time reports, provide the sum of known durations and the number of entries missing a duration.

## Compact

Honor the requested projects and period. If no period is supplied, use monthly files from previous calendar years. Report when none qualify. Preserve monthly originals at `archive/log/YYYY-MM.md`. In `summary/YYYY.md`, capture each month's outcomes, significant decisions, open actions, total recorded duration, count of entries missing duration, and a relative link to the original. Keep project.md and retro.md available in place.

Copy before removing a live log. Verify byte equality, summary links, and links inside the archived original. Preserve original bytes and provide corresponding link targets under archive/ where needed (for example, a symlink from archive/assets to ../assets). Recheck that the source has not changed before removal. On retry, reuse identical archive copies and update the existing month in the summary. If the copies differ, preserve both and report the conflict. Apply late additions and corrections for compacted months to the archived original and refresh the summary. Count each monthly original only once in statistics.
