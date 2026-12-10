---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

# How

Ported from pstack's `how` (MIT, Lauren Tan, cursor/plugins commit 688d288) for Claude Code. Changes: the explainer is one read-only T3 `scout` delegate per the **t3-delegation** skill in place of a Cursor `Task` subagent, since the worker Macs deny the `Agent` tool. Outside T3, do the walkthrough in this session.

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Inside T3 Code, launch one `scout` delegate per `~/.claude/skills/t3-delegation/SKILL.md` that explores and explains in one pass. Its brief says to edit nothing. Give it the user's question and this brief. Outside T3, do this pass yourself in this session.

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the delegate's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
