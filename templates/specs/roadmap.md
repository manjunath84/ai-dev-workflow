<!--
TEMPLATE — specs/roadmap.md. Copy to <project-root>/specs/roadmap.md, fill <placeholders>, delete
this comment. Canonical: phases + MUST vs SHOULD + risk caps. A DEMOABLE skeleton exists at the end
of every phase. Keep the earliest phase small enough to actually finish.
-->

# Roadmap

*Canonical. Phases + **MUST vs SHOULD** + risk caps. Read before expanding scope. Status:
<draft | approved>. A **demoable skeleton exists at the end of every phase.***

## Guiding rule

**Phase <0> is finished before any Phase <1> work begins.** Finishing the core/graded spine is the
priority; product surface follows a solid core. **Scope creep is the #1 risk.**

---

## Phase 0 — <core / gradeable spine>  *(MUST — this alone is a complete deliverable)*

**Goal:** <the smallest end-to-end thing that proves the product and ships the required deliverable.>

**MUST**
- <Capability 1>
- <Capability 2>
- <The required deliverable — eval / report / demo — named explicitly, not deferred.>

**SHOULD** — <cheap nice-to-haves only if time allows.>

**Risk cap:** <the fallback if something threatens the deadline — what you cut, what still ships.>

**Demoable skeleton:** <what you can show at the end of this phase.>

---

## Phase 1 — <next layer>  *(SHOULD — on a green core)*

**MUST (of this phase)**
- <...>

**SHOULD** — <...>

**Risk cap:** <...>

**Demoable skeleton:** <...>

---

## Phase 2 — <depth & deploy>  *(SHOULD / stretch)*

- <Second implementation that proves extensibility — the live "swap one config" moment.>
- <Quality/depth enhancement that produces a measurable before/after.>
- <Deploy + hardening.>

**Risk cap:** ship none of Phase 2 rather than ship Phase 0/1 unfinished. Each item independently
droppable.

---

## Cross-phase deliverables

- [ ] <Deliverable 1 — when it's due.>
- [ ] <Deliverable 2.>

## Open decisions (tracked in `../docs/design.md`)

<Decisions still unresolved — list them so they don't get silently defaulted.>
