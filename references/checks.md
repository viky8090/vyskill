# 32 production readiness prompts

Use the matching numbered sections with the scope, priority and evidence rules in [SKILL.md](../SKILL.md). Preserve the requested mode. In an audit, treat each change as a recommendation. In implementation mode, apply the justified changes and run the tests. For verification, evaluate the existing behavior. All numerical examples are fixtures unless the project adopts them as targets.

For each result, cite the path or component examined, the observed behavior, the test environment and the strongest limitation. Use synthetic data and controlled dependencies. If a prompt's specific tool is absent, assess whether the project already meets the underlying need.

## Performance · 1–7

### 1. Redis caching and data freshness

**Investigate.** Trace a frequently repeated read from its caller to the source of truth. Measure latency, query count, repeat frequency and cardinality. Identify acceptable staleness, personalized fields, permission boundaries and all writers. Check existing HTTP or framework caches and #6 before introducing Redis.

**Implement.** If caching pays off, define a key that includes the resource version, tenant, visibility scope, relevant filters and locale. Authorize before serving cached results. Choose expiry from the freshness budget, invalidate on committed changes, and prevent a slow old read from refilling a stale value after an update. Bound cache waits and simultaneous refills. Decide how much fallback traffic the origin can absorb.

**Exercise.** Compare cold, warm, expired and unavailable cache paths with identical fixtures. Read the same ID as two tenants, revoke access, then race an update with a delayed read. Trigger several concurrent misses and count origin calls.

**Accept and report.** Show hit rate, latency and origin load alongside freshness and isolation results. Reject improvements that leak data or overload the origin during failure. Describe how to bypass the cache and retire only the affected key version.

### 2. Debounced search and response ordering

**Investigate.** Trace input events, composition, URL synchronization, query hooks and rendering. Count requests for one burst of typing and check whether both a handler and an effect issue the same search. Identify the intended behavior for a blank query, pasted text, filters and Enter.

**Implement.** Keep text entry immediate. Debounce only remote work using a delay justified by the interaction. Avoid intermediate requests while an input method is composing text. Flush a pending search once on explicit submit. Cancel obsolete work where possible and reject stale results, errors and loading updates with a generation token covering both text and filters.

**Exercise.** With a controlled clock, type several characters, pause, then issue a second search. Resolve the second response first. Repeat with a late failure, a filter change, cleared input, component removal and navigation back. Test a composed word and Enter just before the timer fires.

**Accept and report.** Compare request counts and time to useful results. Require a single intended lookup per settled burst, correct URL and focus behavior, and no stale result or spinner after clearing or navigating away.

### 3. Lazy loading without delaying the first screen

**Investigate.** Capture a cold-load waterfall at narrow and wide viewports. Identify the actual largest contentful paint element in each layout. Check server markup, hydration, image discovery, preload hints, hidden slides and duplicate requests before changing loading priority.

**Implement.** Keep likely first-screen content discoverable in initial markup. Use native lazy loading for below-the-fold images where supported. Reserve dimensions or a stable aspect ratio and keep appropriate alternative text. Match responsive sources to the rendered slot. Avoid preloading several competing variants of the same hero.

**Exercise.** Compare initial bytes and paint timings under matched throttling. Scroll incrementally through a long list, open a deep link below the fold and navigate back. Simulate a failed image. Inspect the actual request order, including browser prefetch near the viewport, and check layout stability with #10.

**Accept and report.** Identify which images were deferred, which remained eager and why. Show lower unnecessary transfer without a meaningful first-paint regression, missing content, duplicate downloads or unstable placeholders. Revert priority changes that delay the primary image.

### 4. WebP and responsive image delivery

**Investigate.** Inventory the most expensive images by transferred bytes and display frequency. Compare source dimensions with rendered sizes and pixel density. Separate photos, diagrams, transparent artwork, animated media and vector assets. Check whether the existing image pipeline already negotiates formats.

**Implement.** Generate candidates from originals at representative widths. Compare WebP against the current output and other supported formats at similar visual quality. Preserve orientation, intended color, transparency and animation. Use responsive source selection, an appropriate fallback and format-aware caching. Keep originals and avoid an unbounded number of transformations.

**Exercise.** Test small and high-density screens, unsupported formats, transparent edges, readable text, portrait orientation and cached requests with different format support. Inspect the browser's selected URL, MIME type, decoded dimensions and bytes. Check for build-time or on-demand conversion overhead.

**Accept and report.** Provide a short table of representative assets, original and delivered sizes, visual findings and selected variants. Keep the original when savings are negligible or quality falls. Explain how to switch back without breaking URLs or serving a stale representation.

### 5. Pagination with stable ordering and access boundaries

**Investigate.** Trace the list endpoint through its client, authorization filters, database ordering and indexes. Determine whether users need page numbers, continuous scrolling, exact totals or a stable snapshot while records change. Record current response shape and deep-page cost.

**Implement.** Set a bounded page size and deterministic ordering with a unique tie-breaker. Use offsets for suitable small, stable sets or a cursor over the complete ordering tuple for deeper lists. Preserve filter, sort direction and scope across requests. Validate continuation state, reapply authorization every time and document mutation semantics. Preserve existing clients or provide a versioned transition.

**Exercise.** Seed 23 authorized rows with tied sort values plus rows outside the user's scope. Traverse with size five and compare the collected IDs to the expected ordered set. Try an empty set, exact multiples, a stale cursor, changed filters, excessive sizes and a write between pages.

**Accept and report.** Show page lengths, duplicate and omission counts, terminal behavior and representative query cost. Require exact traversal of a fixed snapshot and behavior consistent with the documented contract under change. Check that counts and continuation metadata respect visibility too.

### 6. N+1 queries and batch loading

**Investigate.** Instrument a representative request with sanitized query counts. Include serializers, nested resolvers, template rendering, permission checks and lazy relationships. Compare small and large fixtures under the same cache conditions. Group repeated query shapes and identify which loop or resolver causes them.

**Implement.** Choose selective eager loading, batched lookups, aggregate queries or request-scoped loaders based on relationship size. Preserve row-level access filters, parent pagination, order, null handling and limits on children. Avoid joining several large collections into a multiplicative result. Respect parameter limits when chunking batches.

**Exercise.** Run the same path with 1, 25 and a realistic maximum number of parents. Include missing children, duplicate references, a parent with many children and two tenants. Compare ordered response data before and after, query count, rows returned, memory and elapsed time.

**Accept and report.** Show the query-growth pattern and explain any remaining per-batch cost. Require equivalent visible results and no query per parent for the targeted relation. Keep a regression check on growth that tolerates justified fixed queries and batch boundaries.

### 7. Brotli compression and HTTP negotiation

**Investigate.** Follow a public HTML, JavaScript or CSS asset from build through origin, proxy and CDN. Record content type, transferred and decoded sizes, encoding, cache behavior and where compression already occurs. Identify streams, precompressed media and sensitive dynamic responses that should stay outside the change.

**Implement.** Choose one compression layer. Prefer build-time compression for immutable text when supported. Configure Brotli and supported fallbacks with correct representation metadata, cache variation and validators. Keep runtime work within CPU and latency budgets. Respect the client's [encoding preferences](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept-Encoding).

**Exercise.** Fetch the same asset offering Brotli, gzip, identity and an explicit rejection of Brotli. Alternate clients against a warm cache. Compare decoded bodies with the original, inspect response headers and revalidation, and confirm an already-compressed image remains correct.

**Accept and report.** Report bytes saved by type and encoding, content equality and measured overhead. Require no double encoding or incompatible cache hits. If only the origin is accessible, identify the missing edge check and keep edge behavior unverified.

## User experience · 8–13

### 8. Skeleton loaders and complete loading states

**Investigate.** Map first load, background refresh, partial data, success, empty, permission denial, error and cancellation for the slowest useful screen. Observe fast and slow responses. Identify any blank interval, flash of placeholder content, focus loss or old data shown after switching accounts.

**Implement.** Use a skeleton only where a wait is perceptible and the final geometry is predictable. Match responsive dimensions and preserve useful content during same-scope refreshes. Clear sensitive content on a scope change. Hide decorative shapes from assistive technology, provide a meaningful busy state, respect reduced motion and keep placeholders out of the tab order.

**Exercise.** Control request timing to return instantly, slowly, empty, partially or with an error. Navigate away and back during loading, switch accounts, retry after a failure and verify keyboard focus. Check that a late request cannot end the newer request's loading state.

**Accept and report.** Show a state-to-outcome table or snapshots. Require every settled request to leave the loading state, communicate the correct outcome once and offer a usable recovery path without a disruptive layout jump.

### 9. Optimistic updates and reconciliation

**Investigate.** Identify the mutation, its reversibility, conflict rules, affected views and authoritative response. Separate safe reversible feedback, such as a like, from payments, access grants and other operations whose success must be confirmed. Trace shared caches and pending updates to the same object.

**Implement.** Represent the pending operation explicitly. Keep the last confirmed state and track later user intent separately. Reconcile temporary IDs and server-normalized values. On rejection, remove only the failed change, preserve newer edits and refresh conflicting data. If the outcome is unknown, reconcile before resubmitting a write using #25 where applicable.

**Exercise.** Toggle twice quickly, reject the first request after the second succeeds, reverse the order, return a conflict and simulate a lost response after commit. Check a detail view, a list and a fresh reload. Verify the user can understand and recover from an error.

**Accept and report.** Document each response order and final client and server states. Require convergence with the authoritative record, correct totals and no false success, duplicate item or rollback of an unrelated edit. Fall back to confirmed updates if safe reconciliation is unavailable.

### 10. Layout stability during loading and interaction

**Investigate.** Record a cold navigation and a critical interaction in a performance trace. Identify the elements that move and the earlier event that caused the movement. Inspect missing media dimensions, font swaps, async banners, consent notices, error messages, scrollbars and late hydration.

**Implement.** Reserve realistic space using intrinsic sizes or aspect ratios. Align fallback font metrics where supported. Place late messages so they remain readable without pushing an active control out from under the user. Avoid hiding content or locking the page to a fixed height to improve a score.

**Exercise.** Delay images, fonts and banners independently. Test narrow and wide layouts with zoom and long labels. Capture the target control's position before and after the delayed content arrives. Repeat with keyboard focus and a harmless test action. Inspect movement around input even when excluded from the layout-shift metric.

**Accept and report.** Provide the source of each significant shift, comparable cumulative layout shift measurements and any moved interaction targets. Require stable activation, visible focus and no overlap, clipping or accidental action. Label lab measurements separately from field data.

### 11. Responsive layouts that preserve task completion

**Investigate.** Choose critical journeys and identify the narrowest supported viewport, content breakpoints, longest realistic labels, dense tables, dialogs, fixed navigation and software-keyboard interactions. Inspect actual overflow sources before changing breakpoints.

**Implement.** Make containers and children shrink or wrap safely. Use content-driven breakpoints, preserve reading order and keep primary actions reachable. Scope horizontal scrolling to genuinely two-dimensional content with an accessible way to reach it. Avoid global overflow suppression. Consult [W3C reflow guidance](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) for applicability.

**Exercise.** Complete the journey at a narrow width such as 320 CSS pixels, just above and below each critical breakpoint, on tablet and desktop, and with zoom. Try long translations, keyboard-only use, touch, orientation change and an open mobile keyboard. Check focus inside and after a dialog.

**Accept and report.** Return a viewport-by-task matrix with observed overflow, clipped text, inaccessible controls and fixes. Confirm that users can complete the same core task without unintended page-wide scrolling or obscured controls. Identify emulated checks and any remaining physical-device uncertainty.

### 12. Empty, filtered, denied and failed states

**Investigate.** Trace the API contract, client state and render conditions. Distinguish an empty account, no matches, an out-of-range page, incomplete loading, lost connectivity, permission denial and service failure. Identify where defaults such as an empty array can erase useful error information.

**Implement.** Model mutually distinguishable outcomes. Give each a short explanation and a permitted next step. Offer creation only to eligible users, clear only relevant filters, preserve work on retry and avoid revealing inaccessible resources. Recover predictably when the final item on a page disappears. Coordinate with #8 so empty messaging waits for a confirmed result.

**Exercise.** Seed each outcome independently. Delete the last visible item in a disposable fixture, change filters mid-request, retry after reconnecting and switch between users with different permissions. Activate each offered action using the keyboard and check its destination.

**Accept and report.** Map each input state to the resulting message, action and observed outcome. Require no misleading “no data” message on failure, no unauthorized action, and a route back to a useful state without dropping unrelated input.

### 13. Page transitions, navigation and reduced motion

**Investigate.** Trace navigation from activation to usable destination, including data loading, route guards, history, document title, focus, scroll restoration and pending submissions. Identify whether motion helps orientation or delays input. Preserve a good instant transition when animation would add no benefit.

**Implement.** Integrate with the existing router lifecycle. Keep navigation usable without animation support. Limit motion to non-blocking effects, respect reduced motion and dispose of stale timers, listeners and overlays when superseded. Give the destination a logical focus target and preserve back-navigation context.

**Exercise.** Navigate A → B → C before B finishes, then use Back and Forward. Try a deep link, keyboard activation, slow data, a rejected route and reduced motion. Inspect for duplicate interactive views, stranded focus, unexpected scroll resets, repeated requests or double submission.

**Accept and report.** Compare activation-to-usable time and final URL, title, focus and scroll position. Require one active destination and a working fallback without animation. Disable the effect if it delays interaction or leaves stale controls reachable.

## Security · 14–19

### 14. Password storage and safe Argon2id migration

**Investigate.** Determine who owns credential verification. For a managed provider, document the boundary and inspect available policy evidence without introducing local password storage. For local authentication, review registration, sign-in, reset and import paths, library versions, encoded formats and any compliance requirements. Use synthetic credentials only.

**Implement.** Use a maintained password library with automatic unique salts and built-in verification. Where suitable, benchmark Argon2id against [OWASP password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) and concurrent memory limits. Preserve verification of approved legacy records. Upgrade only after successful verification using a conditional write so an intervening password reset wins. Ensure all serving versions can read new hashes before enabling writes.

**Exercise.** In a disposable store, check new registration, correct and incorrect login, migration, repeat login and a concurrent reset. Verify failures never upgrade a record. Confirm credential material is absent from responses, logs and traces. Measure latency and memory under representative bounded concurrency.

**Accept and report.** Give the library, policy, migration stages, resource budget and compatibility findings without values from stored records. Require existing users to retain access and superseded passwords to stay invalid. Pause upgrades if older instances cannot verify new records.

### 15. Server-only secrets and safe provider calls

**Investigate.** Trace configuration names from the secret store or deployment environment through builds, bundlers, rendered HTML, hydration, logs, error handlers and provider calls. Distinguish documented publishable IDs from privileged credentials. Report locations and categories only. Never print, copy into a report or exercise real credentials during diagnosis.

**Implement.** Move privileged operations behind a narrow server interface. Authorize the caller, validate permitted parameters, enforce tenant scope, constrain provider operations and return only needed fields. Use existing secret injection and least privilege. Fail safely when configuration is missing. For known exposure, identify affected artifacts and the authorized [revocation and rotation process](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).

**Exercise.** Build with a unique synthetic marker and a fake provider. Inspect generated client files, maps, serialized responses, errors, logs and traces for that marker. Use fixture users to show that denied or malformed requests make zero provider calls. Check a legitimate call and missing configuration.

**Accept and report.** Provide a redacted boundary diagram or table and the surfaces checked. Require no privileged marker outside the intended boundary. Keep a known exposure open until retirement of the exposed credential is confirmed, even if the code patch passes.

### 16. Role, ownership and tenant authorization

**Investigate.** Derive the intended policy from product rules and server-side identity sources. Build a compact matrix of subject, tenant, resource relationship, action and expected result. Include anonymous users, owners, peers, administrators and service identities where applicable. Identify enforcement for lists, details, writes, exports, bulk actions and background work.

**Implement.** Use the existing server policy layer to deny unspecified actions and enforce resource ownership and tenant scope on every path. Bind identity to trusted session context. Apply scope before pagination and aggregation. Recheck sensitive changes where permissions can expire. Partition or invalidate cached decisions on role changes. Follow [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

**Exercise.** Use synthetic users across two tenants and known fixture resources. Execute allowed and denied cases directly through the application's test interface, including mixed-ownership batches and a role revoked between requests. Verify response fields, totals, stored records and queued side effects.

**Accept and report.** Show expected versus observed results by policy cell. Require legitimate actions to work and denied actions to disclose no protected data and perform no unauthorized changes. Flag ambiguous business rules for a decision instead of silently broadening access.

### 17. Parameterized SQL and bounded query construction

**Investigate.** Follow application inputs into query builders, raw driver calls, reporting filters, background exports and stored routines. Identify where values, identifiers, operators, list lengths or sort directions affect SQL construction. Check how the actual driver handles placeholders and empty collections.

**Implement.** Bind values using the supported driver or ORM. Map selectable identifiers and ordering to fixed server-owned expressions. Use supported list expansion, handle empty lists explicitly and retain authorization predicates in every branch. Preserve intended literal versus wildcard search semantics. Follow [OWASP SQL guidance](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

**Exercise.** Run repository tests against a disposable instance of the supported database engine when available. Include a name with an apostrophe, Unicode, nulls, empty and multi-item filters, valid descending order and an unsupported sort choice. Inspect sanitized statement templates and parameter metadata separately. Confirm totals, ordering and tenant scoping.

**Accept and report.** Identify the protected call sites, value-binding mechanism, allowed structural choices and test results. Require no untrusted fragments in statement structure and no loss of legitimate results. Record any provider-specific path that a mock could not verify.

### 18. Rate limits with fairness and failure handling

**Investigate.** Identify costly or sensitive operations and existing gateway, application and provider controls. Determine ordinary peaks, legitimate bursts, shared-network usage and whether limits should apply per operation, account, tenant or trusted network identity. Verify how the platform establishes that identity. Use [OWASP rate-limit guidance](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html#rate-limiting).

**Implement.** Choose a bounded policy with explicit windows, burst allowance and recovery. Use atomic shared accounting for a global limit across replicas. Place protection before expensive work where feasible. Define behavior on counter-store failure according to the risk of each route. Return an understandable throttled response with retry guidance and avoid logging raw identities.

**Exercise.** In local tests with a controlled clock and a small quota, check just below, at and above the threshold. Split simultaneous fixture requests across two workers. Exercise independent users, window recovery, counter unavailability and a client that honors the delay. Count downstream operations.

**Accept and report.** Give the policy rationale, enforcement layer, accepted and rejected counts, recovery time and outage behavior. Require ordinary use to remain possible, excess work to be bounded and unrelated users to retain their intended quota. Identify provider limits still needing confirmation.

### 19. Session cookie lifecycle and protected writes

**Investigate.** Map login, external callbacks, privilege changes, refresh, logout, idle expiry and absolute expiry. Identify where cookies are issued and cleared, which origin terminates TLS, whether cross-site use is necessary and which state-changing routes depend on browser credentials. For a bearer-only API document the actual transport.

**Implement.** Apply Secure and HttpOnly to session credentials, choose an explicit SameSite policy compatible with the real flow and minimize domain and path scope. Use framework CSRF protection for cookie-authenticated writes. Renew session identifiers after authentication and privilege changes. Invalidate server-side sessions on logout as the session model supports and clear matching cookie scope. Follow [OWASP session guidance](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

**Exercise.** In an isolated HTTPS browser environment, inspect attributes without values. Verify sign-in and callback, token renewal, an approved write, a fixture write without required CSRF proof, logout, expiry and two open tabs. Confirm the old test session no longer authorizes actions after invalidation.

**Accept and report.** Provide a redacted lifecycle table and distinguish browser observations from configuration. Require intended sign-in flows to work, denied writes to leave state unchanged and expiry to match policy. Identify any untested real-origin or provider behavior.

## Scale and safe retries · 20–25

### 20. Horizontal scaling and shared resource limits

**Investigate.** Define the workload mix, concurrency, latency and availability goals. Identify the bottleneck using existing metrics for CPU, memory, event-loop or thread contention, queues, database connections and provider quotas. Check platform-managed scaling, local state (#22), singleton jobs and readiness (#23) before proposing replicas.

**Implement.** If capacity or redundancy justifies replicas, calculate the worst-case connection budget across web instances, workers, rolling-deployment overlap and reserved administrative capacity. Choose bounds, readiness gates and stabilization intervals that account for startup time. Ensure periodic work runs once per intended schedule. Address a shared database bottleneck before increasing demand on it.

**Exercise.** In a bounded, isolated environment, compare one and multiple instances with the same dataset and arrival pattern. Record useful throughput, p95, error rate, queue delay, pool wait and total connections. Remove one test instance and observe recovery. Stop at predefined resource limits.

**Accept and report.** Present a capacity table, limiting resource, expected operating range and evidence for the selected replica count. Require no duplicate scheduled work, exhausted pools or hidden error growth. Describe safe scale-down and the measured trigger for revisiting a deferred rollout.

### 21. Durable job queues and retry safety

**Investigate.** Separate response-critical work from deferrable work. Trace when the source transaction commits, when the job becomes durable, when the user receives success and when the worker acknowledges it. Identify gaps in which a record can commit without its job, or a worker can repeat an external effect.

**Implement.** Prefer existing durable jobs. Coordinate database changes and publication with an outbox or equivalent guarantee when both must succeed. Enqueue minimal versioned data with a stable operation ID and tenant context. Define leases, concurrency, retryable errors, capped backoff, a quarantine path and authorized status lookup. Acknowledge only after durable completion and reuse #25 for side effects.

**Exercise.** Use a local worker and fake downstream. Simulate publication failure after commit, a worker stop after effect but before acknowledgement, duplicate delivery, permanent failure and redrive. Verify a rolled-back transaction cannot create work. Cover an older queued payload during deployment.

**Accept and report.** Trace one job from acceptance to completion or visible failure. Show attempts, oldest job age, side-effect count and recovery steps. Require no silently lost accepted work and one intended outcome per operation. Explain how to drain or pause consumers without discarding jobs.

### 22. Stateless request handling and shared data consistency

**Investigate.** Inventory state held in process memory, temporary files, local disks, caches, sockets and scheduled tasks. Classify it as disposable, reconstructible or required for correctness. Trace a login, cart update or upload across a restart. Identify any dependency on sticky routing.

**Implement.** Move required cross-request state to an appropriate existing durable or shared mechanism. Keep reconstructible caches local when safe. Define ownership, tenant scoping, expiry, concurrency and conflict handling. Use atomic updates or version checks for competing writes. For a state migration, plan compatibility between old and new versions and reconciliation before retiring the old store.

**Exercise.** In a test environment alternate a single journey across two instances without affinity. Restart one between steps. Update the same cart from two sessions, resume an interrupted upload where supported, expire a session and temporarily remove access to the shared store. Check another user's view separately.

**Accept and report.** Supply a state-location table with lifetime, consistency rule and failure behavior. Require continuity across normal restarts, explicit handling of conflicting writes and no cross-user leakage. Document any intentionally stateful protocol and its reconnect path.

### 23. Load balancing, readiness and draining

**Investigate.** Map the ingress, managed router, service discovery and instances. Identify the unit being balanced, connection reuse, affinity, long-lived streams and deployment shutdown order. Distinguish a process that is alive from one that can safely accept new work. Check whether a shared outage could make all replicas withdraw together.

**Implement.** Reuse platform routing where possible. Choose a policy appropriate to request cost and connection lifetime. Add bounded startup and readiness checks, stop accepting new work before termination and allow in-flight requests to complete within a measured grace period. Align proxy and application deadlines with #29. Avoid replaying non-repeatable writes during failover.

**Exercise.** Route a known mix of short and long requests through a disposable deployment. Start a slow replica, mark an active one unready, drain it during work and reintroduce it. Track admission times, per-instance traffic, in-flight completions, errors and reconnects.

**Accept and report.** Show the routing timeline and measured propagation delay. Require no new assignments after withdrawal takes effect, bounded interruption of long connections, no duplicate writes and successful reintegration. Explain expected skew rather than assuming every instance must receive equal counts.

### 24. Circuit breakers and dependency recovery

**Investigate.** Identify a dependency whose delay or failure consumes shared worker slots or causes cascading failures. Inspect existing clients, service mesh, retries and timeouts first. Determine which outcomes represent downstream health problems and which are expected business responses. Establish the acceptable degraded behavior for each affected operation.

**Implement.** Place the breaker around the dependency and operation that share a failure mode. Define a minimum sample, failure threshold, observation window, cooldown and bounded half-open probes. Combine it with finite deadlines and concurrency limits. Never present a fallback as a successful payment or authorization. Prevent competing retry layers from multiplying calls.

**Exercise.** Use a fake clock and scripted dependency. Run healthy traffic, isolated failures, sustained timeouts, an open period, failed recovery probes and successful recovery. Count actual downstream calls at each stage. Check that unrelated operations remain available and a normal validation error does not open the circuit.

**Accept and report.** Provide a state-transition timeline, call counts and user-visible behavior. Require calls to stop while open except for permitted probes, bounded recovery traffic and automatic return to healthy behavior. Identify how operators can observe a stuck-open breaker or disable a faulty policy safely.

### 25. Idempotency for payments and other retried writes

**Investigate.** Trace one logical operation across UI retries, API handlers, database transactions, jobs, provider calls and callbacks. Identify where an effect can succeed before its response or local record is saved. Check the actual provider's replay, retention and conflict rules. For Stripe, consult its [idempotent request contract](https://docs.stripe.com/api/idempotent_requests).

**Implement.** Generate one stable operation key per intended action and reuse it across attempts. Scope it to the authenticated principal or tenant and operation. Atomically claim it under a uniqueness constraint with a canonical request fingerprint. Reject changed input under the same key. Define in-progress, confirmed, failed and uncertain states. Reauthorize before replay, store a safe result and propagate a stable downstream key. Reconcile uncertain outcomes before issuing another effect. Handle repeated callbacks separately.

**Exercise.** With a fake provider or sandbox, issue simultaneous duplicates, lose a response after success, interrupt local persistence after provider acceptance, deliver a duplicate callback and retry with changed input. Test an independent second purchase, another tenant and an expired key.

**Accept and report.** Show provider effects, durable records and returned outcomes per logical action. Require exactly one intended effect for retries, distinct legitimate operations to work and unknown outcomes to remain pending until resolved. If provider guarantees are insufficient, document the remaining reconciliation step and hold automatic retries.

## Reliability and recovery · 26–32

### 26. Automated backups and proven recovery

**Investigate.** Inventory databases, file and object stores, critical configuration, keys needed for recovery and dependencies between them. Identify the acceptable data loss window (RPO) and time to resume service (RTO). Review actual successful recovery points, coverage, retention, deletion protection, access separation and alert delivery. Distinguish replication from recovery after accidental deletion.

**Implement.** Configure scheduled backups or point-in-time recovery appropriate to each store. Protect copies from the same failure that affects the primary. Define restore order, version compatibility, access requirements, consistency checks, failure alerts and cleanup. Avoid placing production data or credentials in uncontrolled environments.

**Exercise.** Restore an approved copy into a separate disposable target with outbound side effects disabled. Record the simulated incident time, newest recovered committed record and elapsed time to usable service. Verify relationships, files, permissions and a representative read and write. Exercise a missing backup or failure notification using a safe fixture.

**Accept and report.** Compare measured data loss and recovery duration to both targets. Report the recovery point, scope, integrity checks, elapsed time and cleanup. A scheduled job alone leaves recovery Unknown. A synthetic rehearsal verifies the procedure only. Never overwrite the live dataset during a drill.

### 27. Structured logs with correlation and redaction

**Investigate.** Follow a normal request and a failed operation through gateway, application, worker and provider boundaries. Identify missing context, duplicate stack traces, inconsistent severity, high-volume events and sensitive fields introduced by libraries or exception handlers. Inspect existing collection and retention controls.

**Implement.** Use the existing structured logger with a stable event name, UTC time, severity, service, release, route template, outcome, duration with units and correlation identifiers. Propagate a bounded request or job ID. Prefer an allowlist of attributes, redact nested fields and avoid raw headers, bodies and query strings. Route audit events according to access and retention rules. Consult [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).

**Exercise.** Capture a successful request, a failed provider call, a retried job and a multiline exception using synthetic sensitive markers. Parse emitted records, trace the sequence by ID and check all outputs for forbidden values. Simulate an unavailable log sink in isolation and observe application behavior.

**Accept and report.** Provide a sanitized sample and reproducible lookup. Require accurate severity and outcome, parseable events, no secret markers and bounded behavior during sink failure. State which downstream destinations and retention settings remain unverified.

### 28. OpenTelemetry traces across service boundaries

**Investigate.** Map a critical journey from inbound request to client calls, storage, queue publication and worker completion. Check existing auto-instrumentation, collector configuration and sampling before adding spans. Identify lost context, duplicate spans and unbounded labels.

**Implement.** Use supported instrumentation for the installed stack. Follow [OpenTelemetry context propagation guidance](https://opentelemetry.io/docs/concepts/context-propagation/). Connect producer and consumer work with the correct parent or links for fan-out and batches. Use bounded names, sanitized attributes, error status and trace-log correlation. Limit baggage at trust boundaries. Configure sampling, queue limits, export timeouts and shutdown flushing.

**Exercise.** Capture synthetic traces in a local collector. Delay one dependency, fail another and retry a queued task. Run independent requests concurrently to detect context leaks. Check sampled and unsampled behavior, then disconnect the collector and observe memory, latency and completion.

**Accept and report.** Show a sanitized trace tree or link map. Identify the slow operation from the trace and distinguish overlapping spans from serial work. Require correct request separation, connected async work, useful error attribution and bounded overhead when exporting fails. State where tracing coverage ends.

### 29. End-to-end timeouts, cancellation and retry budgets

**Investigate.** Draw the deadline chain across client, proxy, handler, downstream client and database. Include pool acquisition, connection setup, response reading, retries, backoff and cleanup. Find unbounded waits, work that continues after disconnect and retry loops at multiple layers. Separate streaming and long-running job semantics.

**Implement.** Start from the caller's acceptable total wait. Reserve time for cleanup and response delivery. Pass remaining time and cancellation into each supported layer, using the smaller of the local cap and remaining budget. Give retries one owner. Retry only transient, repeatable operations with bounded attempts and randomized backoff. For writes, verify #25 before retrying an uncertain result. See [AWS guidance on retries](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

**Exercise.** Use a stub to delay connection, first byte and body completion separately. Simulate upstream cancellation, a transient error followed by success, a permanent error and a lost write response. Count calls, wall time and released connections.

**Accept and report.** Show a budget table and actual elapsed time including all attempts. Require no new calls after expiry, no orphaned work where cancellation is supported, reusable resources and no duplicate side effects. Identify unavoidable background work and how it is reconciled.

### 30. Integration tests that protect real user journeys

**Investigate.** Rank journeys by user harm and likelihood of regression. Trace a representative action through routing, identity, validation, persistence, asynchronous work and provider boundaries. Identify which existing tests replace the exact component whose integration matters. Choose an observable business outcome for each new case.

**Implement.** Use the project's test runner, real application entry point and disposable storage with production-like migrations. Use deterministic fixtures, independent identities and scoped cleanup. Keep external services behind realistic contract fakes or approved sandboxes. Control time and IDs where useful. Await explicit completion signals with a deadline instead of sleeping.

**Exercise.** Cover success, a denied action, invalid input, a downstream failure and a retry where relevant. Assert response, persisted state, emitted jobs or events and absence of forbidden side effects. For static sites, test the built artifact, asset paths and critical navigation. Run the focused case, then the affected suite, repeat in a clean environment and vary order when practical.

**Accept and report.** Map risks to tests, give commands, pass/fail/skip counts and remaining mock boundaries. Demonstrate that the regression case detects the original failure when feasible. Report flakiness or missing services explicitly. A mocked provider cannot establish a live contract.

### 31. Automated rollback and release compatibility

**Investigate.** Trace the release pipeline from an immutable artifact through deployment, health evaluation and promotion. Identify the last known-good artifact and compatible configuration, database versions, queued messages, feature flags, caches and external side effects. Determine whether the previous application can read data written by the new one.

**Implement.** Define rollout stages, health and business signals, observation window, minimum traffic, failure threshold and behavior when telemetry is absent. Prefer backward-compatible migration stages. Stop promotion on uncertain health. Allow automated reversal only when the previous version is compatible. Otherwise specify a safe feature disablement or forward repair. Bound recovery attempts and escalate if recovery fails.

**Exercise.** In a disposable deployment or pipeline simulator, run a healthy release, an unhealthy canary, missing metrics, insufficient traffic, incompatible schema and failed recovery. Test an in-flight job and a record created by the new version. Verify what the previous artifact can actually process.

**Accept and report.** Give a trigger-to-action decision table, timeline, restored version, data integrity results and post-recovery health. Require a healthy release to proceed, an unhealthy one to halt and an unsafe rollback to stay blocked. Distinguish simulation evidence from a real rehearsal. Never automatically reverse destructive data changes.

### 32. p95 latency and actionable service alerts

**Investigate.** Define where timing starts and stops, the audience, route template, method, outcome, window, unit and target. Check whether timeouts, cancellations, cached responses and failed requests are counted. Compare user-facing timing with server timing where both exist. Identify low-volume routes that make a percentile unstable.

**Implement.** Record a duration distribution with bounded dimensions. Place useful histogram resolution near the objective. Aggregate compatible distributions across replicas before calculating the percentile. Avoid averaging instance percentiles or using raw URLs and user IDs as labels. Include throughput, error rate, timeout count and missing-data behavior. Refer to [Prometheus histogram guidance](https://prometheus.io/docs/practices/histograms/) when applicable.

**Exercise.** Feed a known sample such as 90 requests at 100 ms and 10 at 2 s across unevenly loaded replicas. The raw nearest-rank p95 is 2 s. Compare the reported estimate with its bucket bounds. Repeat with sparse traffic, no data and a prolonged slowdown. Confirm alert activation and recovery with test destinations.

**Accept and report.** Provide the query or calculation, sample count, window, units, observed percentile and alert decisions. Require the slow tail to be visible, errors to remain visible alongside latency and absent traffic to be distinguishable from healthy traffic. Link the affected route to the next diagnostic step.
