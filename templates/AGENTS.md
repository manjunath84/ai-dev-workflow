<!--
TEMPLATE — AGENTS.md (tool-neutral working agreement).
Copy to <project-root>/AGENTS.md, fill every <placeholder>, delete this comment + the guidance notes.
AGENTS.md is the SOURCE OF TRUTH read by ALL agents. Codex and many tools read AGENTS.md natively;
for tools that look elsewhere, add a thin mirror that points here:
  - Claude Code   -> CLAUDE.md
  - Gemini CLI    -> GEMINI.md
  - Cursor        -> .cursor/rules (or .cursorrules)
  - Antigravity / other -> that tool's rules file
Each mirror is ~5 lines: "Rules live in AGENTS.md. Read it." + the non-negotiables. Never duplicate
the full content into a per-tool file — it drifts.
-->

# AGENTS.md — Working Agreement (<Project Name>)

**Applies to ALL agents — any AI coding tool (Codex, Claude, Cursor, Gemini, Antigravity, the review
agent, anything future).** This is the tool-neutral source of truth. Per-tool files are thin mirrors
that point here. **Rules do not change with the tool.**

*Status: <draft | in force>. The design it governs (`docs/design.md`) is <pending review | approved>.*

## 1. What we're building

<1–3 sentences: what this is, who it's for. Link the deeper docs:>
Full design: `docs/design.md`. Decision reasoning: `docs/architecture-decisions.md` (or `docs/decisions/`).

## 2. The gates (no skipping)

1. **No code until the plan is approved.** Flow: brainstorm → spec (`docs/design.md`) → reviewed →
   implementation plan → build. Architecture is settled *before* implementation.
2. **Builder is never the sole judge.** The agent that writes code does **not** get the last word on
   whether it's correct or done. A **different model or a fresh context** reviews every non-trivial
   change. Never one context grading itself.
3. **Evidence before "done".** "It should work" is not done. Show **lint + test output** and, for
   user-facing behavior, a **live run / screenshot**. Green is demonstrated, not asserted.
4. **Scope changes go through `specs/`.** Read `specs/roadmap.md` before expanding scope. Finish the
   current phase before starting the next.

## 3. Project guardrails (review-blockers — a reviewer rejects a change that violates these)

<List YOUR project's non-negotiable invariants. These are what a reviewer hard-rejects on. Examples —
replace with your own:>
- **<Architectural boundary>** — e.g. "pure core / thin view: no framework imports in the core layer."
- **<Data/correctness invariant>** — e.g. "<X> is captured at the source, never reconstructed later."
- **<Safety/honesty invariant>** — e.g. "the system refuses rather than fabricating when unsure."
- **<Extensibility rule>** — e.g. "swap implementations via interface + config, not scattered `if`s."
- **<Secrets rule>** — secrets via env only; never committed, never logged.

## 4. Two cheap habits (mandatory)

- **Never quote a number/fact you haven't just re-derived.** Prices, version numbers, model/param
  counts, dates *drift*. Re-check the source before writing it down.
- **Reference calls are copied verbatim, never paraphrased.** External API signatures, model/resource
  IDs, dimensions, and request schemas are pasted from the official source into
  `specs/<feature>/requirements.md` — not reconstructed from memory.

## 5. Hard "don'ts"

- **Do NOT replicate any starter/reference/sample solution** in or near this repo. Use as a hint at
  most; diverge deliberately and be able to explain why. (Copying shows no thinking.)
- **Do NOT <project-specific anti-goal>** — e.g. "couple this to <other project> / claim a thesis that
  isn't true here."
- **Do NOT add scope ahead of a finished current phase.** Finishing the graded/core spine is the
  priority. Scope creep is the main project risk.

## 6. Definition of done (per change)

- [ ] Lint clean + tests pass — **output shown**, not claimed.
- [ ] New behavior covered by a test (logic) or a demonstrated run (UI).
- [ ] Reviewed by a different model / fresh context (gate #2).
- [ ] No guardrail (§3) violated.
- [ ] Docs/specs updated if scope or architecture moved.

## 7. Map of the project's own docs

- `specs/mission.md` — why · audience · in/out of scope.
- `specs/tech-stack.md` — layers + binding guardrails.
- `specs/roadmap.md` — phases, MUST vs SHOULD, risk caps.
- `docs/design.md` — full design.
- `docs/decisions/` — ADRs for significant choices made during the build.
