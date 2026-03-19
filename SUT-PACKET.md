# Mission Brief: Hivemind Native Runtime (Real Opencode)

## Objective
Validate Hivemind as a production-grade local-first orchestration system by running real end-to-end development work through the real native runtime and a real Opencode model connection.

This test campaign must prioritize `hivemind/ops/roadmap/phase-4.5-native-runtime-hardening.md`, but it must also verify foundational and adjacent capabilities from:
- `hivemind/ops/roadmap/phase-1.md`
- `hivemind/ops/roadmap/phase-2.md`
- `hivemind/ops/roadmap/phase-3.md`
- `hivemind/ops/roadmap/phase-3.5-interlude-db-migration.md`
- `hivemind/ops/roadmap/phase-4.md`

## SUT And Source Of Truth
- SUT repository: `/home/antonio/programming/Hivemind/hivemind`
- Hivemind docs root (`@hivemind.docs`): `/home/antonio/programming/Hivemind/hivemind/docs`
- CLI guide: `/home/antonio/programming/Hivemind/hivemind/docs/design/cli-semantics.md`
- Primary roadmap focus: `/home/antonio/programming/Hivemind/hivemind/ops/roadmap/phase-4.5-native-runtime-hardening.md`

## Non-Negotiable Test Constraints
1. Use real Hivemind runtime behavior and real Opencode model connectivity.
2. Do not fake runtime success with mocked model outputs.
3. Every checklist item must build or evolve a real runnable program (CLI, API, service, or multi-repo system) through Hivemind workflows.
4. Start simple and increase complexity by tier.
5. Monitor logs/events/telemetry meticulously and treat missing observability as a bug.

## Real Runtime Requirements
- API key and runtime model are provided via process environment variables.
- Agents must verify runtime availability and model connectivity before execution-heavy work.
- For Hivemind native runtime validation scenarios, configure runtime model from `OPENROUTER_MODEL_ID` and credentials from `OPENROUTER_API_KEY`.
- Prefer native runtime mode when testing native features; compare with external adapters where required for non-regression.

## Test Progression (Simple -> Complex)
1. Foundation program: single-repo CLI utility.
2. Governance-aware service: project docs/templates/constitution.
3. Native execution: typed tools and graph query integration.
4. Hardening stress: sandbox, approvals, network policy, exec sessions, retries/fallback, state durability, secret handling.
5. Industry roleplay programs: fintech/healthcare/e-commerce, with strict operational and compliance-like expectations.

## What Must Be Validated Across Phases
- Phase 1-2 fundamentals: event authority, deterministic replay, structured errors, CLI contracts, task/flow lifecycle, scope model, concurrency, multi-repo semantics.
- Phase 3/3.5 governance: governance storage/events, constitution lifecycle/enforcement, graph snapshot/query staleness gates, deterministic governance replay/repair, SQLite canonical store + JSONL mirror compatibility.
- Phase 4 native contracts: native event family, blob provenance, typed tool engine safety, and graph-query runtime substrate.
- Phase 4.5 hardening: startup hardening, env sanitization, sandbox/approval orchestration, dangerous-command policy, managed network approvals, interactive exec session safety, transport retries/fallback, durable runtime DB, secrets/readiness gates, and Sprint 58 parity gaps.

## Mandatory Observability Protocol (Every Item)
1. Capture full agent stdout/stderr and execution logs under the run directory.
2. Collect Hivemind event evidence with correlation filters (`project`, `flow`, `task`, `attempt`) and include raw excerpts.
3. Validate both canonical and compatibility traces where applicable:
   - `~/.hivemind/db.sqlite`
   - `~/.hivemind/events.jsonl`
4. Record command timelines and exit codes for key lifecycle operations.
5. Confirm failures are explicit, attributable, and typed (no silent failures).
6. If behavior is unexpected but not clearly broken, file as DX or observability gap with concrete reproduction.

## Artifact Expectations Per Run
Inside each item run directory, produce:
- `research/` notes tied to docs/roadmap clauses.
- `tests/` scripts/harnesses that execute real workflows.
- `results/` logs, event dumps, command transcripts, failure artifacts.
- `<ENTRY_ID>-FINAL-REPORT.md` with:
  - PASS/FAIL/WARNING verdict.
  - Bug findings (severity, reproduction, expected vs actual).
  - DX improvements (friction, unclear docs, missing diagnostics, ergonomics).
  - Explicit phase mapping (which roadmap clauses were validated).

## Reporting Focus
Report both product bugs and operator/developer experience improvements:
- Bug classes: correctness, reliability, policy bypass, determinism regression, observability gaps, security/sandbox/network control failures.
- DX classes: unclear CLI behavior, poor error hints, missing docs, hard-to-debug event trails, brittle workflows.

## Developer Roleplay Requirement
Execute each scenario as if you are an industry engineer shipping under real constraints:
- clear delivery target,
- deadline pressure,
- production safety expectations,
- need for reproducible diagnostics and rollback confidence.
