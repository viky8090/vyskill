<div align="center">

# Vyskill

**A production readiness skill for Codex and Claude Code**

[![Codex skill](https://img.shields.io/badge/Codex-Skill-0F766E?style=flat-square&labelColor=223047)](https://developers.openai.com/codex/skills/) [![Claude Code skill](https://img.shields.io/badge/Claude%20Code-Skill-B4532A?style=flat-square&labelColor=223047)](https://code.claude.com/docs/en/skills) [![32 checks](https://img.shields.io/badge/Checks-32-2859B3?style=flat-square&labelColor=223047)](#check-catalog) [![MIT license](https://img.shields.io/badge/License-MIT-6653AB?style=flat-square&labelColor=223047)](LICENSE)

[Install](#installation) &nbsp; · &nbsp; [Usage](#usage) &nbsp; · &nbsp; [Sample review](#sample-review) &nbsp; · &nbsp; [All 32 checks](#check-catalog) &nbsp; · &nbsp; [Agent instructions](SKILL.md)

</div>

Vyskill uses 32 engineering checks to help you decide **what should block a launch, what can wait, and how to verify a fix**. Ask your coding agent to review an entire application or investigate one failure, such as a double charge after a timeout.

The skill guides the agent through your code, configuration and tests. Each finding ties a decision to evidence and identifies what still needs to be checked in staging or production.

## Installation

Choose your agent and run its command in a terminal with Git installed. These commands work in Bash, Zsh and PowerShell.

**Codex**

```sh
git clone https://github.com/viky8090/vyskill.git "$HOME/.agents/skills/vyskill"
```

**Claude Code**

```sh
git clone https://github.com/viky8090/vyskill.git "$HOME/.claude/skills/vyskill"
```

Open a new session in your application project. Invoke `$vyskill` in Codex or `/vyskill` in Claude Code. The skill itself needs no additional packages, API keys or background services. To run your project's tests, the agent needs the project's usual dependencies.

<details>
<summary><strong>Manual installation and updates</strong></summary>

Download the [source ZIP](https://github.com/viky8090/vyskill/archive/refs/heads/main.zip), extract it, and rename the extracted folder to `vyskill`. Place it in your agent's skills directory. Check that `SKILL.md` sits directly inside `vyskill` and that `references/checks.md` is present.

For a Git installation, run the matching update command.

**Codex**

```sh
git -C "$HOME/.agents/skills/vyskill" pull --ff-only
```

**Claude Code**

```sh
git -C "$HOME/.claude/skills/vyskill" pull --ff-only
```

If you installed an earlier version under another name, keep only one active copy to avoid duplicate skill entries. Preserve any local edits before replacing a manual installation.

</details>

## Usage

Choose a mode based on whether you want a review, a code change or proof that a fix works. Each example works in either agent with the matching invocation.

### Audit a release without editing files

```text
$vyskill Audit this release against all 32 checks. Keep the project
unchanged. Lead with launch blockers, cite the relevant files and test results,
and separate verified behavior from assumptions about our hosting provider.
```

### Fix a specific failure

```text
/vyskill Apply checks #25 and #29 to checkout. Customers sometimes
pay twice after a timeout. Reproduce the problem with a fake payment provider,
fix the retry path, and add a regression test. Report the charge count and
elapsed time. Keep live payments and deployments out of scope.
```

### Verify a fix before merging

```text
$vyskill Verify #6 on the orders endpoint without changing the code.
Compare query counts for 1 and 25 orders with the same cache settings.
Check response ordering and tenant isolation. Identify any remaining query
that runs once per order.
```

## Sample review

**Illustrative decision · Hold checkout release.** The payment provider accepted the first request, but the app timed out before saving the receipt. Retrying created another charge.

| Check | Status | Evidence | Next step |
| --- | --- | --- | --- |
| #25 · Idempotency | **Gap** | One test order produced two charges in the sandbox. | Reuse the operation key and replay the lost-response case. |
| #29 · Timeouts | **Gap** | A five-second provider attempt outlived the gateway's three-second deadline. | Propagate the remaining deadline and give retries one owner. |
| #26 · Backups | **Unknown** | The nightly job ran. No restore result was available. | Restore an isolated copy and measure recovery time and data loss. |
| #30 · Integration | **Verified** | The normal checkout test created one order and one receipt. | Keep this test and add the timeout case before release. |

The agent can also mark an item **Deferred** with a reason and a trigger to revisit it, or **N/A** when the underlying feature is absent. One confirmed blocker can outweigh many passing checks.

## Check catalog

Select a check to open its full investigation, implementation guidance, test scenarios and acceptance criteria. IDs are stable so you can reference them in issues and pull requests. For a launch review, start with security, recovery and critical transactions.

[Performance](#performance) · [User experience](#user-experience) · [Security](#security) · [Scalability](#scalability) · [Reliability](#reliability)

### Performance

| ID | Check | What to test | What a pass looks like |
| ---: | --- | --- | --- |
| 1 | [Redis caching](references/checks.md#1-redis-caching-and-data-freshness) | Race a delayed cache refill against an update, then simulate a cache outage. | Warm reads reduce origin work. Updates stay fresh, tenants stay isolated and fallback load stays bounded. |
| 2 | [Search debouncing](references/checks.md#2-debounced-search-and-response-ordering) | Type rapidly, change filters and return older responses last. | Only the latest intent controls results and loading state. Explicit submission runs once. |
| 3 | [Lazy loading](references/checks.md#3-lazy-loading-without-delaying-the-first-screen) | Inspect cold loads on mobile and desktop, then scroll and open a deep link. | The main image loads promptly, offscreen transfers decrease and no content goes missing. |
| 4 | [WebP and responsive images](references/checks.md#4-webp-and-responsive-image-delivery) | Compare formats at real display sizes, including transparency and high-density screens. | Selected images preserve quality, use fewer bytes where practical and fall back correctly. |
| 5 | [API pagination](references/checks.md#5-pagination-with-stable-ordering-and-access-boundaries) | Traverse tied sort values across pages and change filters mid-session. | Every authorized row appears once on a fixed snapshot. Invalid cursors fail predictably. |
| 6 | [N+1 queries](references/checks.md#6-n1-queries-and-batch-loading) | Compare query growth as a list grows from one parent record to many. | Related reads run in bounded batches without changing order, visibility or response data. |
| 7 | [Brotli compression](references/checks.md#7-brotli-compression-and-http-negotiation) | Alternate Brotli, gzip and uncompressed clients against the same warm cache. | Each client gets a supported encoding and identical decoded content with measured savings. |

### User experience

| ID | Check | What to test | What a pass looks like |
| ---: | --- | --- | --- |
| 8 | [Skeleton loaders](references/checks.md#8-skeleton-loaders-and-complete-loading-states) | Switch accounts during a slow load, then simulate empty and failed responses. | Placeholders clear on completion. Focus stays usable and prior account data never appears. |
| 9 | [Optimistic updates](references/checks.md#9-optimistic-updates-and-reconciliation) | Reject an earlier edit after a later edit succeeds. | Only the failed change rolls back. Lists, detail views and the server agree after reconciliation. |
| 10 | [Layout stability](references/checks.md#10-layout-stability-during-loading-and-interaction) | Delay fonts, banners and images while a checkout control is focused. | The intended control stays reachable and stable. Shift measurements confirm the improvement. |
| 11 | [Responsive layouts](references/checks.md#11-responsive-layouts-that-preserve-task-completion) | Complete a task at narrow widths, with zoom, long labels and an open mobile keyboard. | Controls remain visible and usable without clipping or unintended page-wide scrolling. |
| 12 | [Empty states](references/checks.md#12-empty-filtered-denied-and-failed-states) | Compare a new account, no matches, denied access and service failure. | Each outcome explains what happened and offers an appropriate, permitted next action. |
| 13 | [Page transitions](references/checks.md#13-page-transitions-navigation-and-reduced-motion) | Navigate rapidly, use Back and Forward, then repeat with reduced motion. | URL, title, focus and scroll state match the active view. Stale controls cannot intercept input. |

### Security

| ID | Check | What to test | What a pass looks like |
| ---: | --- | --- | --- |
| 14 | [Password storage](references/checks.md#14-password-storage-and-safe-argon2id-migration) | Review who owns authentication. For local passwords, test Argon2id migration during a concurrent reset. | Existing accounts retain access, superseded passwords stay invalid and upgrade costs fit the resource budget. |
| 15 | [Server-only secrets](references/checks.md#15-server-only-secrets-and-safe-provider-calls) | Use a synthetic marker during a build and inspect client bundles, responses, errors and logs. | The marker stays within its intended boundary. Denied requests make zero privileged provider calls. |
| 16 | [Authorization](references/checks.md#16-role-ownership-and-tenant-authorization) | Test role, ownership and tenant boundaries, including a role revoked between requests. | Allowed actions succeed. Denied actions reveal no protected data and cause no unauthorized changes. |
| 17 | [SQL parameterization](references/checks.md#17-parameterized-sql-and-bounded-query-construction) | Review raw queries and exercise apostrophes, Unicode, empty lists and unsupported sort fields. | Values use bound parameters, structural choices are constrained and access filters remain intact. |
| 18 | [Rate limiting](references/checks.md#18-rate-limits-with-fairness-and-failure-handling) | Cross the quota concurrently on two workers, then advance the test clock. | Excess work stays bounded, other users retain their quotas and normal access recovers on schedule. |
| 19 | [Session security](references/checks.md#19-session-cookie-lifecycle-and-protected-writes) | Exercise login, callbacks, protected writes, privilege changes, expiry and logout over HTTPS. | Cookie policy supports the intended flow, invalid sessions lose access and denied writes leave data unchanged. |

### Scalability

| ID | Check | What to test | What a pass looks like |
| ---: | --- | --- | --- |
| 20 | [Horizontal scaling](references/checks.md#20-horizontal-scaling-and-shared-resource-limits) | Compare throughput, latency and connection use across replica counts, then remove one replica. | Useful capacity meets the target without exhausting shared pools or duplicating scheduled work. |
| 21 | [Durable queues](references/checks.md#21-durable-job-queues-and-retry-safety) | Stop a worker after a side effect but before acknowledgment, then redeliver the job. | Accepted work completes once or reaches a visible failure state with a safe recovery path. |
| 22 | [Stateless servers](references/checks.md#22-stateless-request-handling-and-shared-data-consistency) | Move a cart or upload between instances, restart one and issue competing updates. | Required state survives restarts, conflicts follow a defined rule and users remain isolated. |
| 23 | [Load balancing](references/checks.md#23-load-balancing-readiness-and-draining) | Start a slow replica and drain an active one during long-running requests. | Traffic reaches ready instances, in-flight work drains within budget and recovered instances rejoin safely. |
| 24 | [Circuit breakers](references/checks.md#24-circuit-breakers-and-dependency-recovery) | Simulate sustained dependency timeouts, failed probes and eventual recovery. | The breaker limits downstream calls, preserves unrelated operations and restores traffic after recovery. |
| 25 | [Idempotent writes](references/checks.md#25-idempotency-for-payments-and-other-retried-writes) | Retry a payment after a lost response, overlap duplicates and repeat a callback. | One intended purchase produces one charge. Conflicting input is rejected and uncertain outcomes are reconciled. |

### Reliability

| ID | Check | What to test | What a pass looks like |
| ---: | --- | --- | --- |
| 26 | [Backup recovery](references/checks.md#26-automated-backups-and-proven-recovery) | Restore an approved copy into an isolated environment and check records and files. | Measured data loss and time to usable service meet the agreed recovery objectives. |
| 27 | [Structured logging](references/checks.md#27-structured-logs-with-correlation-and-redaction) | Follow a failed request through a worker retry using synthetic sensitive values. | Events are parseable and correlated, sensitive values stay out of logs and sink failures remain bounded. |
| 28 | [OpenTelemetry tracing](references/checks.md#28-opentelemetry-traces-across-service-boundaries) | Delay a dependency, follow a queued job and disconnect the collector. | Traces identify the slow operation across boundaries without mixing concurrent requests or blocking the app. |
| 29 | [API timeouts](references/checks.md#29-end-to-end-timeouts-cancellation-and-retry-budgets) | Delay connection and response stages, cancel a request and count downstream attempts. | All attempts respect the overall deadline, resources are released and uncertain writes are handled safely. |
| 30 | [Integration tests](references/checks.md#30-integration-tests-that-protect-real-user-journeys) | Run a critical journey through real application boundaries with isolated data and provider fakes. | Success, denial, failure and retry cases assert durable state and side effects across clean runs. |
| 31 | [Rollback safety](references/checks.md#31-automated-rollback-and-release-compatibility) | Rehearse an unhealthy release, missing telemetry and a schema the prior version cannot read. | Promotion stops when health is uncertain. Recovery preserves data and unsafe reversals remain blocked. |
| 32 | [p95 latency](references/checks.md#32-p95-latency-and-actionable-service-alerts) | Distribute a known slow tail across unevenly loaded replicas and repeat with no traffic. | The aggregate percentile exposes slow requests. Alerts distinguish healthy, slow and missing data. |

## How the skill works

1. **Investigate.** Trace the relevant code path, identify who could be affected and record a baseline.
2. **Implement when requested.** Apply a focused change using the existing stack. In an audit, keep the project unchanged and describe the proposed fix.
3. **Exercise failure paths.** Use isolated fixtures to test retries, access boundaries and recovery alongside the normal path.
4. **Report the evidence.** Cite the files, commands and observed outcomes. List anything that still needs verification.

The [skill instructions](SKILL.md) define scope and priorities. The [engineering prompts](references/checks.md) contain the detailed scenarios. A local pass applies to the conditions tested. Deployment and live-data changes require separate authorization.

## License

[MIT](LICENSE) © 2026 [viky8090](https://github.com/viky8090)
