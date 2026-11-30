---
name: work-tracker
description: Maintain local Markdown project histories. Use for recording work, project retrospectives, feedback and time reports, annual self-assessments, or log compaction.
---

# Work Tracker

Use the user's specified absolute directory, then `WORK_TRACKER_DIR` (fall back to the legacy `WORK_LOG_DIR` if unset), then `~/work-history` as the storage root. Read-only requests create no files.

Converse in the user's language. For new saved prose, use the language requested for this entry or the “Record language” default in `<root>/preferences.md`. If neither is set, ask before writing. Update that line only when the user chooses a default, preserving other settings. A one-off choice applies to that entry alone. Translate older entries only on request. Preserve identifiers and links.

## Locate the project

Search `<root>/*/project.md`, including closed projects. Match names, aliases, scope, tickets, and product areas. For related code, compare Git remote host and repository path (strip credentials, protocol, and trailing .git), or local path if no remote exists. Check module scope in shared repositories. For email or meetings, match subject, team, agenda, or deliverable.

Consult recent entries and archived summaries to distinguish candidates. Reuse a unique match. If still ambiguous, ask for the distinguishing fact. For a new project, choose a short unused folder name and create project.md with its name, one-line scope, status, and known identifiers. File later fixes there. When development resumes, mark the project active and retain prior closure dates and reflections.

## Record the work

Write one dated bullet per outcome in `<project>/log/YYYY-MM.md`, using the work date or today's local date for current work. Include duration only if reported or measured. For repeated requests, update the existing entry with new facts.

Capture the need, the user's action and method, and the verified result. One sentence often suffices. Use indented details for consequential decisions or evidence. Put outstanding tasks beneath the entry as checkboxes with owner and due date when known. On completion, check the original item and refresh its archived summary if applicable. Omit transcripts, command output, and empty fields.

When impact is known, state what changed for whom. Include the evidence: a metric with its measurement period, or a concrete qualitative outcome such as a team adopting the new process. If impact matters but is unclear, ask “What became easier or possible as a result?” If it is too early to tell, record the verified work now and add dated evidence to the same entry when available.

Use the conversation and relevant artifacts first. For code, inspect diffs, commits, tests, and available run results. For non-code work, read the supplied material and ask one tailored question covering material gaps in the user's role, method, outcome, or next step. For code, ask only about consequential facts the evidence cannot settle. If the user skips a question, record what is known.

- **Bug or investigation:** Describe the trigger and symptom, evidence for the cause, change made, and test scenario or manual check. Distinguish suspected causes from confirmed ones and tests added from tests observed or reported to pass.
- **Performance:** Identify the workload, bottleneck evidence, and specific design change. Include comparable before/after measurements with units and conditions when available. Label projected gains as estimates.
- **Design or research:** Record the constraint that decided between alternatives, or the question, method, and finding.
- **Coordination:** Capture the obstacle, user's intervention, and decision or pending response. A sent proposal establishes what was requested.

Example monthly entry:

```markdown
- 11-30 · 45 min · Fixed duplicate charges after payment timeouts (#214).
  - Cause and fix: Traces showed a new payment key on retry. Reused the original key.
  - Verification: The timeout-and-retry test now observes one charge. It observed two before the fix.
  - Impact (12-07): Support reported no duplicate-charge tickets in the first week after release, down from six the previous week.
```

For photos and screenshots, summarize legible decisions, figures, and actions. Clarify consequential unreadable details. Omit signatures and incidental contacts. If asked to retain an original, copy the accessible file under `assets/` with a unique name and link it from the entry.

## Close and review

On closure, mark project.md closed and date it. If no reflection was supplied, ask once for a sentence or two on what went well, what disappointed, or what to change next time. Save only the user's reflection under the closure date in `retro.md`, even if supplied later. Closure stands if the user skips it.

For feedback, group reflections in the requested period by recurring concern or improvement attempt. Distinguish one-off observations and label your suggestions. Cite project, date, and source. For time reports, sum known durations and count entries missing duration.

For annual self-assessments, use summaries to locate the year's current and archived originals. Cite each representative achievement once by project, date, and entry. Connect the user's contribution to evidenced impact, clarify unclear team credit, draw improvements from reflections, and put unfinished work under future plans. Draft in chat by default.

## Compact

Use the requested projects and period, defaulting to months in prior calendar years. Report if none qualify. Keep project.md and retro.md in place.

1. Copy each monthly original to `archive/log/YYYY-MM.md`. Reuse byte-identical copies. On conflict, preserve both and report it.
2. Update that month in `summary/YYYY.md` with outcomes and observed impact, significant decisions, open actions, total duration, missing-duration count, and a relative link to the original.
3. Verify byte equality and links from the summary and within the archive. Preserve relative asset paths, for example with `archive/assets` pointing to `../assets`. Recheck the live source is unchanged before removing it.
4. Apply late edits for compacted months to the archived original and refresh its summary. Count each month's entries only once.
