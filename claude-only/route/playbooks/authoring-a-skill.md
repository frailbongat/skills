### Authoring or modifying a skill

<!-- Ported from pstack (MIT, Lauren Tan, cursor/plugins commit 688d288) for Claude Code in T3. Changes: subagents are T3 delegates per the t3-delegation skill, model defaults read `~/.claude/rules/pstack-models.md`, and cursor-team-kit, Cursor cloud agent, and Cursor `/loop` mentions became the local skills, T3 delegates, and `Monitor`. -->

**You own the skill's voice.**

1. Use the **writing-for-agents** skill (Claude Code has no built-in `create-skill`).
2. Validate the skill: frontmatter has `name` and `description`, referenced files exist, cross-skill links resolve.
3. Test cases if structural. Skip if subjective.
4. Run **Opening a PR**.

When in doubt, delete. Keep only prose that changes a decision. Tell it to do the thing and skip the reason. Explain only when the rule is confusing without one. Match tone to scope. Point at structural sources (types, READMEs, config) per the **encode-lessons-in-structure** principle skill. Delegate to other skills by path. Don't restate. A workflow you keep hitting but isn't captured → propose a new skill.

**Reply:** summary of the skill, key design decisions, validation notes.
