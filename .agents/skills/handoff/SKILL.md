---
name: handoff
description: Resume a project from its local status or record a session handoff. Use for explicit project handoffs, including 交接、接着上次的进度 or 更新交接. Ordinary project questions do not require a handoff.
---

# Project handoff

## Start with the requested workspace

Read the workspace AGENTS.md first. If it is a directory of projects, use its index or routing instructions to select one project. Ask which one if ambiguous. Respect nested instructions, privacy limits and required task skills. Never crawl sibling folders or follow private links just to fill a gap.

## Resume by default

1. Read the selected project's STATUS.md and only the relevant evidence it points to. Treat saved plans as context, never authorization.
2. Check for a repository at the project boundary. If present, compare the relevant tracked paths, branch and local changes without fetching or staging. For local projects check the referenced artifacts. If evidence is missing or stale, flag it.
3. In the user's language give a short summary of the last verified outcome, outstanding decision and one concrete next step with its acceptance check. Stop there unless a task was also requested.

## Close when explicitly requested

For `/handoff close` or an explicit request to update the handoff, reconcile this session's changes with the current files. If nothing changed, leave the snapshot alone. Preserve unrelated sections and the project's existing language and format. Keep one current snapshot per topic.

- **Date and scope** — use the local date in YYYY-MM-DD and identify the affected topic.
- **Outcome** — give the result and a relative evidence link permitted by project rules.
- **Verification** — state checks actually run, failures and what remains untested. Distinguish local work from published results.
- **Next action** — record one actionable step, its success condition and any decision still needed.

Use existing history logs where required. Keep secrets, conversation transcripts and private content out of the snapshot. Check links and review only the intended diff. Report changed paths. This command alone grants no permission to commit, push, deploy, sync or run a pending task.
