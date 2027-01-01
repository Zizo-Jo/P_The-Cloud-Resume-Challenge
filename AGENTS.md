# Contributor guide

## Handoff

Read STATUS.md and README.md first. Check the branch and working tree before changing files. Keep unrelated work intact. After material changes, refresh the dated snapshot with evidence, the next action, open questions and checks run or skipped. Use Git history for past changes. Keep unpublished data, credentials and machine-specific details out of tracked files.

Review docs/runbook.md before infrastructure changes. Work locally with mocked services first. Inspect workflow path filters before pushing code. Keep Terraform state and credentials private. Obtain explicit authorization for live AWS operations, deployment or changes to bootstrap roles.

Use `/handoff` for a read-only summary or `/handoff close` to refresh the snapshot. If slash commands are unavailable, follow `.agents/skills/handoff/SKILL.md`.
