---
name: ai-dev-workflow
description: Use when starting or steering a software project built with AI coding agents (greenfield or brownfield) — spec-driven development, approval gates before code, builder/reviewer separation across any models, and evidence before "done". Triggers when you're about to let an agent write code, set up a repo for AI work, onboard an agent to an existing codebase, or claim something is finished.
---

# Running AI Coding Projects

## Overview

**Direct AI agents like a team with a written constitution and approval gates — and never let the agent that built something be the sole judge of whether it's right or done.** The discipline is tool-neutral: the builder might be Codex, Claude, or an in-house agent; the reviewer is a *different* model or a *fresh context*. Rules don't change with the tool.

## When to Use

Starting a new AI-built project · onboarding an agent to an existing codebase · any moment an agent is about to write non-trivial code · before claiming a task "done". **Skip for** a throwaway script or 10-minute spike.

## The Core (every project)

1. **One tool-neutral working agreement + per-tool mirrors.** Rules live in `AGENTS.md` ("applies to all agents — Claude, Codex, Cursor…"); mirror into each tool's file (`CLAUDE.md`, etc.). *Brownfield: derive it from existing code/tests/CONTRIBUTING, then write it down.*
2. **No code until the plan is approved.** Brainstorm → spec → plan → build (`superpowers:brainstorming` → `writing-plans` → `executing-plans`, or your equivalent). Architecture is approved *before* implementation.
3. **Separate builder from reviewer.** The writer never gets the last word — a different model or fresh context reviews (`review`, `codex` challenge). Any pairing, as long as it's not one context grading itself.
4. **Evidence before "done".** Run lint + tests, show output (`health`, `qa`, `verify`). "It should work" isn't done.

## Optional Modules (skip-gates noted)

| Module | Greenfield | Brownfield | Skip when |
|---|---|---|---|
| **Constitution / SDD** (`specs/`) | Author fresh | **Reverse-engineer** from code, get sign-off, log divergences | Throwaway |
| **Guardrails as review-blockers** | Write the non-negotiables list | Infer invariants from code + tests | No real invariants |
| **Pressure-test the idea first** (`office-hours`, `plan-ceo-review`) | Yes — kill gimmick scope early | New features only | Requirements fixed |
| **ADRs** (`docs/decisions/`) | Per decision | Per decision | No arch choices |
| **Reproducible deps + verified deploy** | At deploy | At deploy | Not deploying |

**Constitution = `specs/` (canonical, read before changing scope):** `mission.md`, `tech-stack.md`, `roadmap.md` (keep a demoable skeleton per phase). Per feature: `specs/<date-slug>/requirements.md` with **reference calls verbatim** — API signatures, model ids, schemas copied from source, never paraphrased. *Brownfield: don't assume a blank slate — reverse-engineer it, confirm with the human, introduce gates incrementally.*

**Scaffold from `templates/` — don't improvise the shape.** Copy this skill's stack/tool-agnostic skeletons (`AGENTS.md`, `specs/{mission,tech-stack,roadmap}.md`, `decisions/adr-template.md`) and fill every `<placeholder>`. Greenfield: fill fresh. Brownfield: reverse-engineer the same files from code/tests. **Mirroring:** `AGENTS.md` is the source of truth (Codex + many tools read it natively); for a tool with its own rules file (`CLAUDE.md`, `GEMINI.md`, Cursor/Antigravity), add a ~5-line pointer — never a full copy (it drifts).

**Two cheap habits:** never quote a number/fact you haven't just re-derived (pricing, params, dates drift); reproducible deploy = lockfile → pinned deps → install in a *clean* env → smoke-check the live URL before announcing.

## Phase map (tools are examples — swap freely)

Idea → Plan → Build → Review → Verify → Security → Ship → After. Bind each to whatever your stack offers. This Claude setup binds them: `office-hours` → `writing-plans`+`plan-eng-review` (`autoplan` runs the gauntlet) → `executing-plans` → `review`/`codex` → `health`/`qa`/`verify` → `cso` → `ship`→`land-and-deploy`→`canary` → `document-release`/`retro`.

## Common Mistakes

- **Builder reviews itself** — same context catches nothing; use a fresh reviewer.
- **Rules only in `CLAUDE.md`** — a Codex/other run ignores them; keep `AGENTS.md` as source, mirror out.
- **Claiming green without running** — always show lint/test output.
- **Skipping the constitution on brownfield** "because code exists" — that's exactly when you reverse-engineer it.
- **Replicating the reference/starter solution** — diverge deliberately; copying shows no thinking.

## Sister skill

For the *architecture* of honest AI/data apps (pure core / thin view, the LLM never inventing numbers, sourced data, demo-safe), use **`honest-ai-app`**.
