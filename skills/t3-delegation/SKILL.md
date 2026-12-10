---
name: t3-delegation
description: Route a task to the right T3 Code subagent when running inside T3 Code. Use before starting work yourself inside T3, when choosing among scout, researcher, worker, reviewer, and oracle, when running T3 delegates in parallel, or when briefing one.
---

Use this skill only inside T3 Code: env `CLAUDE_CODE_ENTRYPOINT` is `t3-code`, or `mcp__t3-code__delegate_task` is available. Outside T3, use `paseo-delegation`. Never launch Paseo agents from inside T3.

T3 has no saved profiles. The profiles below are the Paseo profiles from `~/.paseo/config.json`, set by hand on each `delegate_task` call.

Keep the profile's model and effort. Override them only when a line in `~/.claude/rules/pstack-models.md` names the role you are launching. `scout` and `researcher` always keep their profile settings.

## Which profile

- Recon in code you have not read yet goes to `scout`.
- Docs, APIs, versions, and anything about the outside world goes to `researcher`.
- Checking whether a research brief's claims hold up goes to `evidence-auditor`, never the agent that wrote the brief.
- Implementation goes to `worker`. One writer per task.
- Implementation that is UI work, cross-cutting design, concurrency, or a subtle algorithm goes to `worker-high`. UI work means screens, layout, styling, or anything checked with screenshots.
- Every diff, plan, or PR gets a fresh `reviewer` before I see it. One review round per diff, capped as in Review rounds.
- A decision that feels risky gets `oracle` before you act on it.
- Security audits, vulnerability hunts, and pen-test requests go to `security-auditor`.
- Anything else that is well specified goes to `delegate`.

## How to launch one

Call `delegate_task` with:

- `target.providerInstanceId`: `"claudeAgent"`
- `target.model` and `target.options` (`{effort: ...}`) from the table
- `role` from the table
- `task`: the first line is `Read ~/.claude/skills/route/worker.md before anything else.`, the second is `Follow the role brief in ~/.paseo/agent-roles/<brief>.md.`, then the self-contained brief, then the HARD RULE block
- `title`: short name of the task
- `mode`: `"async"` (use `"wait"` only if this turn cannot continue without the result)
- `runtimeMode`: leave unset, so it inherits
- `isolation`: see Where the work lands

| Profile | target.model | effort | role | Brief |
|---|---|---|---|---|
| scout | claude-sonnet-5-5 | medium | research | scout.md |
| researcher | claude-sonnet-5-5 | medium | research | researcher.md |
| evidence-auditor | claude-opus-5-5 | high | review | evidence-auditor.md |
| worker | claude-opus-5-5 | medium | implementation | worker.md |
| worker-high | claude-opus-5-5 | high | implementation | worker.md |
| reviewer | claude-opus-5-5 | high | review | reviewer.md |
| oracle | claude-opus-5-5 | xhigh | general | oracle.md |
| delegate | claude-opus-5-5 | medium | general | delegate.md |
| security-auditor | claude-opus-5-5 | high | general | security-auditor.md |

`scout`, `reviewer`, `oracle`, and `evidence-auditor` are read-only by their brief only. T3 has no read-only runtime mode (narrower modes pause for approval), so say "do not edit files" in their brief as well.

## Where the work lands

The work lands in my session: its checkout and the branch I am on. Delegate with `isolation: "shared"` (the default), so a worker commits on this branch, except in these 3 cases, which use `isolation: "worktree"` (a new checkout from the parent commit; uncommitted edits stay out, so commit first):

1. The task belongs to another repo. Pass that repo's T3 project as `target.projectId` with `isolation: "worktree"` for every worker and reviewer on the task.
2. Two writers run at the same time in this repo. Give one of them `isolation: "worktree"`. When its work passes review, bring its commits onto my branch (fast-forward or merge). The task is done only once its commits sit on my branch.
3. A route playbook will open a PR while my session sits on main or on a branch with unrelated work. Follow the Worktree rule in `route/playbooks/opening-a-pr.md`, using `isolation: "worktree"` for every worker and reviewer on the task.

## Fresh agents

Start a fresh delegate for every task and every fix round, so each starts with a small context. `delegate_task` passes no parent history, so brief it with file paths, commit hashes, and the findings to fix. Send a follow-up to a running child (`t3_thread_send`) only to answer a question it asked mid-task.

## Only the top session delegates

When your prompt starts with "Read ~/.claude/skills/route/worker.md" or "Follow the role brief in ~/.paseo/agent-roles/...", or names a role brief under any home folder's `.paseo/agent-roles/`, you are a subagent. Do your task and hand back. End your report by naming the reviewer or follow-up agent the work needs, and let the top session launch it. This covers skills that launch agents, such as `interrogate`.

The one exception is `security-auditor`: it may delegate its own recon, hunter, critic, and verifier subagents, as its brief says. Those are the last level and never delegate.

## Running them

Run delegates in parallel when their tasks do not depend on each other. Launch one reviewer per diff, and brief it to check correctness, tests, and unnecessary complexity in one pass. Skills that run a panel on purpose, such as `interrogate` and `arena`, keep their panels.

When 2 or more agents will work in the same code, run one `scout` first and tell it to write its Code Context to `/Volumes/Dock/tmp/recon/<task>.md` (on a machine with no `/Volumes/Dock`, such as `josh-mac-mini`, use `~/tmp/recon/<task>.md`). Name that file in every later brief, and tell the agent to read it before the source and open only the files it needs beyond it. Read the file yourself instead of the source it covers.

Each delegate starts with zero context, so make the brief self-contained. Name files by path and let the agent read them instead of pasting their contents. To pass on a finished delegate's report, read it with `task_status` and put the needed parts (or a file path you wrote it to) in the next brief.

End every brief, for every profile, with this block, pasted verbatim:

```
HARD RULE — never print a secret:
- No cat/grep/head/tail/less/sed on `.env*` or `~/.config/litflows-secrets/*`, even through a redactor.
- No env, printenv, export -p, set -x, or process.env logging.
- No ariaSnapshot, page.content(), HTML dumps or traces of a page with a filled password field.
- No `convex env get` on a secret; use `convex env list | grep -c '^NAME'`.
- Check keys only with `grep -c '^NAME=' <file>` or `test -n "$NAME"`.
- If something leaks, stop and name the key, never the value.
```

Keep the `taskId` of each delegate. Keep working after launching; T3 wakes you when a child finishes. Do not call `task_status` on a running task before its completion wakes you. Stop a delegate that is no longer needed with `task_cancel`.

Before you end a turn with delegates out, check each `taskId` once with `task_status`. Act on every `result_available` report in this turn. End the turn only when every delegate you launched is still working or its report is read. One check at turn end is not a poll.

Name the delegates you launched and what each one is for, one line each.

## Before the reviewer

You own every delegate's work. When a `worker` or `worker-high` hands back, read its full diff with `git diff <base>..HEAD`, not only `--stat`, and check it against the brief yourself. Brief the reviewer only after that, and name the base and head sha in its brief.

## Review rounds

- One full review per diff.
- Fix every P0 and P1 in one fresh `worker` round. Then one fresh `reviewer` re-checks only those fixes, not the whole diff.
- A P2 or P3 goes into the verdict as a note. It gets no fix round of its own unless the fix is one line you make yourself.
- If a P0 or P1 survives the re-check, stop launching rounds and report it open with the reviewer's evidence.

## Schedules

Use T3 `schedule_task` instead of Paseo schedules.

1. Before `schedule_task`, run `list_scheduled_tasks` and copy the project, prompt layout, and isolation of an existing one.
2. A schedule prompt that deletes or sends gets a fresh `reviewer` before `schedule_task`, like any diff. The reviewer checks that each rule in the prompt is safe to run unattended.
3. Dry-run the exact prompt in the same project and isolation the schedule will use. Turn deletes off and leave every other step on.
4. Create it with `enabled: false` and enable it (`schedule_task` with `scheduledTaskId` and `enabled: true`) only once its prompt file is on the branch it starts from.

<!-- Copied from the Work mini's local skill and committed here so every Mac gets the same copy. Changes: the role brief path is `~/.paseo/agent-roles` in place of one Mac's home folder, each kickoff opens with the route worker.md line, and the diff read and review-round cap were added after the 2026-12-10 worker audit. -->
