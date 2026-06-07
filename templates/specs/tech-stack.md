<!--
TEMPLATE — specs/tech-stack.md. Copy to <project-root>/specs/tech-stack.md, fill <placeholders>,
delete this comment. Canonical: layers + BINDING guardrails (a reviewer rejects violations).
Keep stack choices here; keep the *reasoning* in docs/architecture-decisions.md or docs/decisions/.
-->

# Tech Stack

*Canonical. Layers + **binding guardrails** (a reviewer rejects violations). Status: <draft | approved>.
Deep reasoning: `../docs/architecture-decisions.md`.*

## Layers

```
<Top-level runtime / framework>
├── View / interface:  <how users interact>
├── <Auth / access, if any>
├── Core (pure, no framework imports):
│   ├── <interface 1> — <one-line role>
│   ├── <interface 2> — <one-line role>
│   └── <key flow / state machine, if any>
├── <External provider impl> — <note any MANDATORY constraint, e.g. "≥1 call via <required service>">
└── <Datastore iface> — <local impl> → <deploy impl>
```

## Language & tooling

- **<Language + version>**, **<dependency/lockfile tool>** (lockfile committed), **<linter/formatter>**,
  **<test runner>**.
- <Key frameworks/libraries and the ONE reason each is here.>
- <Anything you are deliberately NOT using, to prevent over-engineering.>

## Binding guardrails (review-blockers)

<The invariants a reviewer hard-rejects on. Mirror §3 of AGENTS.md but at stack-level detail. Examples:>
1. **<Layering boundary>** — e.g. "no framework imports inside `core/`."
2. **Pluggability = interface + config preset, not scattered conditionals.** New provider/store = a new
   class implementing the interface + a config entry. No `if provider == ...` in business logic.
3. **<Data/correctness invariant>.**
4. **Reference calls verbatim.** External model/resource IDs, dimensions, and request schemas are
   **copied from the official source** into `specs/<feature>/requirements.md` — never paraphrased.
5. **Secrets via env only.** API keys never committed, never logged.

## Unverified specifics (resolve in the spike before locking)

<List the facts you must CONFIRM against the live source before hardcoding. Do not guess these.>
- <Exact external model/resource IDs + any dimension/shape that must match elsewhere.>
- <Capability questions — does the provider support <feature> your design assumes?>
- <Measured latency / quotas / free-tier limits that feed your targets.>

## Reproducible deploy (when you deploy)

Lockfile → pinned deps → install in a **clean** env → build artifact → **smoke-check the live URL**
(one real end-to-end action succeeds) **before** announcing the deploy.
