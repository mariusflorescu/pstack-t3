---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

A skill named in bold or in backticks, or run as `/<name>`, is the file `../<name>/SKILL.md` beside this skill's directory, and a principle named without its prefix is `../principle-<name>/SKILL.md`. Read the file and follow it. Most pstack skills are user-only, so your skill tool cannot load them.

Every `delegate_task` call follows the defaults in the Subagents section of `../poteto-mode/SKILL.md`.

## 1. Explain

Spawn one `delegate_task` child with `mode: "async"` and title `judgment and prose: how <question>`. Read the `judgment and prose` role from `~/.config/pstack/pstack-models.md` and pass its entry as `target`. Omit `target` when the role is `auto` or `inherit-parent`, or when the file or role line is missing, so the child runs on the parent thread's model. With no file, say so and suggest `/setup-pstack`. If `delegate_task` rejects a configured entry, use the closest model of the same provider that `orchestrator_capabilities` lists, and say so.

The child gets only its brief. Begin the brief with `Read <absolute poteto-mode directory>/worker.md before anything else.` Add the user's question and this prompt:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

The brief says `read-only: inspect only, no writes, no git commands`. End the turn after spawning and let the completion notification wake you.

## 2. Present

Present the child's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
