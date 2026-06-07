# ai-dev-workflow

A tool-agnostic **skill** for running software projects built with AI coding agents — spec-driven
development, approval gates before code, builder/reviewer separation across any models, and evidence
before "done". Works with any agent that supports skills (Claude Code, Codex, Cursor, Gemini,
Antigravity, …); rules don't change with the tool.

## What's inside

- **`SKILL.md`** — the workflow: the core disciplines (working agreement, no-code-until-approved,
  builder ≠ reviewer, evidence before done), optional modules, and the phase map.
- **`templates/`** — fill-in-the-blank, **stack- and tool-agnostic** scaffolds you copy into a project:
  - `templates/AGENTS.md` — the tool-neutral working agreement (with a tool→rules-file mirroring guide)
  - `templates/specs/{mission,tech-stack,roadmap}.md` — the project constitution
  - `templates/decisions/adr-template.md` — an Architecture Decision Record

## Install

Clone into your agent's skills directory:

```bash
# Claude Code
git clone https://github.com/manjunath84/ai-dev-workflow.git ~/.claude/skills/ai-dev-workflow
# Codex / other agents
git clone https://github.com/manjunath84/ai-dev-workflow.git ~/.agents/skills/ai-dev-workflow
```

## Use

Invoke the skill when starting or steering an AI-built project. It scaffolds the constitution from
`templates/`, holds the approval gate before code, and keeps the builder from grading its own work.

## The core idea

Direct AI agents like a team with a written constitution and approval gates — and never let the agent
that built something be the sole judge of whether it's right or done. The builder might be any model;
the reviewer is a *different* model or a *fresh context*.
