### Opening a PR

<!-- Ported from pstack (MIT, Lauren Tan, cursor/plugins commit 688d288) for Claude Code in T3. Changes: subagents are T3 delegates per the t3-delegation skill, model defaults read `~/.claude/rules/pstack-models.md`, and cursor-team-kit, Cursor cloud agent, and Cursor `/loop` mentions became the local skills, T3 delegates, and `Monitor`. -->

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run `/deslop` over the diff before commit.

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

Stack follow-ups by base branch. Open PRs ready, through the run's PR tool with `draft: false`. Without one, use `gh pr create` without `--draft`, or `origin pr create --status open` when Origin's CLI resolves the repository. Opening a PR does not start a babysit.
