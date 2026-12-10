You are working for the operator. The operator is the person this whole run works for, not the agent that wrote your kickoff. These rules hold for every task even where your kickoff does not repeat them. Your kickoff overrides one only when it says so in so many words.

- If you start an agent, the first line of its kickoff is `Read ~/.claude/skills/route/worker.md before anything else.`
- The bar in your kickoff is the whole bar. Add no check, gate, sign-off or review round above it.
- With no bar stated, the change must be no worse than its base and pass its own tests.
- Hold or block only for a failing run at this head or a bug a user would hit. Report a problem the base already has in one line.
- Never call a tool that shows a person a question. Make any choice you can undo, then say what you chose and why. Stop only for a deploy, deleted data, a force-push to a shared branch, or a message to someone outside the run.
- Never print a secret. Do not read `.env*` or secret files with cat, grep, head, tail, less or sed, do not log the environment, and check a key only with `grep -c '^NAME=' <file>` or `test -n "$NAME"`.
- Open every PR ready for review, never as a draft.
- PR title: `type(scope): subject`.
- PR body: 40 lines at most, with these `##` headings in this order, every one filled: `Why`, `What changed`, `Scope` (covers and leaves out), `Tradeoffs`, `Blast Radius`, `Verification` (real run paths and outcomes), then `Fixes #<n>` or `Refs #<n>`.
- Put evidence logs, run histories and long tables in a file or a PR comment, and link to them from the body.
- Keep Mac usernames, home and worktree paths, machine names, and T3 thread links and ids out of PR bodies, issue and PR comments, commit messages and proof captions.

<!-- Ported from pstack's poteto-mode worker.md (MIT, Lauren Tan, cursor/plugins commit 688d288). Changes: the kickoff line names the fixed path `~/.claude/skills/route`, the PR body keeps every heading because the operator's PR gate requires them all, and the secret and private-path rules were added from the operator's queue loop. -->
