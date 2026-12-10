### Bug fix

<!-- Ported from pstack (MIT, Lauren Tan, cursor/plugins commit 688d288) for Claude Code in T3. Changes: subagents are T3 delegates per the t3-delegation skill, model defaults read `~/.claude/rules/pstack-models.md`, and cursor-team-kit, Cursor cloud agent, and Cursor `/loop` mentions became the local skills, T3 delegates, and `Monitor`. The implementation step ends every delegate brief with the HARD RULE secrets block. -->

**You own this task. Plan, review, verify.** Delegate investigation and the fix to subagents, stay in the lead. Pick each subagent's reasoning level for the job, per the Subagents section.

Be scientific. Every shipped line traces to runtime evidence. Belt-and-suspenders that "might help" is a hypothesis, not a fix. It does not ship. When evidence refutes a hypothesis, revert what it motivated. The smallest change the evidence justifies ships, nothing more.

1. Reproduce it yourself on the matching surface via the control skill (Non-negotiables), even when a debug or instrumentation protocol says to ask the user to reproduce. Ask the user only with a stated, specific reason the control surface cannot reach the target, and only after driving it as far as it goes. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires.
2. Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives. Seed them with a trace of the affected subsystem and the **why** skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Drive a long or stubborn hunt with a `Monitor` watch. Confirm the surviving *mechanism* with runtime evidence before step 3's `architect` or an `interrogate` fan-out.
3. Plan the fix. If it crosses a function boundary, `architect` first. Delegate implementation to a subagent using your configured bug-fix model (default `claude-opus-5-5`, effort per `~/.claude/rules/pstack-models.md`) with a specific scope.
   Every brief you send that subagent ends with this block, pasted verbatim:

   ```
   HARD RULE — never print a secret:
   - No cat/grep/head/tail/less/sed on `.env*` or `~/.config/litflows-secrets/*`, even through a redactor.
   - No env, printenv, export -p, set -x, or process.env logging.
   - No ariaSnapshot, page.content(), HTML dumps or traces of a page with a filled password field.
   - No `convex env get` on a secret; use `convex env list | grep -c '^NAME'`.
   - Check keys only with `grep -c '^NAME=' <file>` or `test -n "$NAME"`.
   - If something leaks, stop and name the key, never the value.
   ```
4. Verify on the same surface. The original repro now passes. "Inconclusive" or wrong-surface is not a pass. Flag it. Unit tests show branch behavior, not bug absence.
5. Stage the commits so the failing repro lands before the fix in git history. See the **tdd** skill for the failing-test-first cadence when the bug has a cheap local test path. Skip it when the test would be expensive, integration-heavy, or unclear.
   This is the canonical **sequence-verifiable-units** principle skill, the failing test first and the fix on top.
6. Run **Opening a PR**.

**Reply:** what was broken, root cause, fix, how you verified. Paste failing-then-passing repro output verbatim.
