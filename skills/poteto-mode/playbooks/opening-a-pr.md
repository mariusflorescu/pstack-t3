### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk and keep unrelated work out of it. Launch a `t3_thread_launch` worktree thread when this thread is not already isolated. Rebase into small, landable commits. Run the bundled **deslop** skill over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Keep the body under 40 lines, a one-minute briefing with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs`, `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch. Open every PR ready with `gh pr create` without `--draft`, then call `link_pull_request` with its full URL at once for each stack layer. Opening a PR does not start a babysit.
