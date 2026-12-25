---
name: preflight-32
license: MIT
description: Audit, plan, implement, or verify production readiness for a web app, API, or service. Use for launch reviews, production hardening, or specific numbered checks from the 32-prompt checklist for performance, UX, security, scale, and reliability.
---

# Preflight 32

Work toward the user's release decision or requested fix. Preserve the original check numbers in [the 32 engineering prompts](references/checks.md). Read the relevant prompts before doing the work. A heading starts with three hash marks, a space, and the check number followed by a period. For a full review read all five groups, one at a time if needed.

| IDs | What to inspect |
|---|---|
| 1–7 | Redis caching, debounced search, lazy images, WebP, pagination, N+1 queries, Brotli |
| 8–13 | Loading placeholders, optimistic updates, layout stability, responsive UI, empty states, transitions |
| 14–19 | Password storage, secret handling, authorization, SQL binding, rate limits, sessions |
| 20–25 | Replicas, queues, shared state, routing, circuit breakers, idempotent writes |
| 26–32 | Backups, logs, traces, deadlines, integration tests, rollback, p95 latency |

## Determine scope and mode

- **Audit or plan** when asked to review readiness, identify gaps, or advise. Keep the project unchanged. Inspect existing evidence and run appropriate non-mutating checks in isolation. Describe proposed changes and tests separately from observed results.
- **Implement** when asked to harden, fix, or make the app production ready. Inspect first, then edit and test the applicable parts of the requested scope. Continue through independent batches. An implementation request should produce working changes when the project permits them.
- **Verify** when asked to confirm a fix. Reproduce the stated acceptance conditions against the target revision. Report any remaining gap without silently changing the target.
- **No runnable project** means the output is a design assessment or a plan. Use supplied evidence. Ask only for missing inputs that materially change the next step. Never invent runtime results.

A named feature or ID limits the review. Follow cross-references only when they affect its correctness. A full review accounts for IDs 1–32 exactly once in the final ledger. Reuse a single experiment across related checks when it actually exercises them.

## Build the evidence

1. Read project instructions, preserve existing edits and locate the real build, test and deployment configuration. Identify the target revision and environment. Check framework and provider behavior for the versions in use when it matters.
2. Trace a high-value journey from entry point through permission checks, persistence and external effects. Include what happens on cancellation, failure, retry and recovery. For static content, trace delivery, rendering and publishing instead.
3. For each applicable prompt, identify the invariant, failure cost and current evidence. Establish the comparison workload and acceptance target before tuning. Use existing product targets or state a provisional assumption. Example numbers in the prompts are test fixtures.
4. Run a baseline where feasible. Identify existing failures separately. Use the repository's own tooling and isolated fixtures. Never expose secrets, customer records or sensitive payloads in reports. Distinguish configuration in source control from what is active in a deployment.

## Prioritize and execute

- Start with plausible unauthorized access or disclosure (#14–19), recoverability (#26), lost or duplicate writes (#21, #25), and critical journeys (#30). An unknown recovery path can block a risky migration even when every unit test passes.
- Add diagnostics needed to evaluate the work (#27–29, #32). Address measured speed and usability issues (#1–13) in impact order. Check release safety (#31) before a risky rollout.
- Introduce new infrastructure only when demand, failure cost or availability requirements justify it. For example, fix an N+1 query before deciding whether a cache still pays off. Verify shared state and resource budgets before increasing replica count.
- In implementation mode, make reversible batches. Capture the failing behavior first when possible, add regression coverage, apply the smallest coherent change, then repeat the original experiment and run affected project checks. Avoid weakening tests or removing safeguards to get a pass. If a batch regresses behavior, isolate the cause and correct your own change or stop that batch. Continue unrelated safe work.
- Use local substitutes or approved non-production environments for fault injection, load, payment, restore and release drills. Keep live changes, billable provisioning, credential rotation and deployments within explicit authorization. If blocked, provide any feasible local patch plus the exact remaining external verification step.

## Deliver a decision another agent can reproduce

Lead with the highest-impact finding, its effect on users, and whether evidence supports proceeding, holding, or obtaining more evidence. For a narrow task, limit the conclusion to that path. Avoid a percentage score that hides critical failures.

| Status | Evidence rule |
|---|---|
| Verified | The acceptance condition was observed in the named scope. Cite a result. |
| Gap | Concrete evidence contradicts a required condition. Explain impact and the smallest remedy. |
| Unknown | Necessary access, evidence, baseline or test is missing. Give the precise next check. |
| Deferred | The issue can wait for an explicit reason. Identify the event or threshold that would reopen it. |
| N/A | The underlying use case is absent. State the architectural reason. |

Use a compact ledger with ID, status, priority, evidence and next action. Group IDs only when the same reasoning applies. Prioritize release blockers, then near-term fixes, then improvements. If a local test passes but a required provider setting is unknown, record the local result and keep the release-level check Unknown. State any known gap even when other evidence is missing.

For changed code, include files and symbols, tests or commands with actual outcomes, material before/after observations, remaining risks, and how to reverse a risky change. Separate tests run from tests proposed. Answer in the user's language.

**Example of partial evidence** — #26 · Unknown. A nightly backup job is configured. No isolated restore has been observed. Before the schema migration, restore a recent copy to a disposable target, check representative records and file references, then compare actual data loss and elapsed recovery time with the agreed limits.
