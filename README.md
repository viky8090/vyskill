# Preflight 32

**A production readiness skill for Codex and Claude Code.** Review all 32 checks before a release, or pick one problem and ask the agent to reproduce it, fix it, and show what changed.

[Read the 32 checks](references/checks.md) · [See the agent instructions](SKILL.md) · [MIT license](LICENSE)

## Try it

Start with a read-only review in the project you plan to ship.

```text
Use $preflight-32 to audit this release without editing files.
Account for all 32 checks. Lead with anything that should block launch,
cite the evidence, and tell me which results still need a staging test.
```

For a focused fix, give the agent the symptom and the relevant check numbers.

```text
Use $preflight-32 for #25 and #29. Checkout sometimes charges twice
after a timeout. Reproduce the failure with a fake payment provider,
fix the retry path, and show the number of charges and elapsed time.
Keep live payments and deployment out of scope.
```

In Claude Code, start either request with `/preflight-32` in place of `Use $preflight-32`.

## Install

Clone the skill into one of the following personal skill directories. If you already installed it, update that copy to avoid duplicate entries.

**[Codex](https://developers.openai.com/codex/skills/)**

```sh
git clone https://github.com/viky8090/preflight-32.git "$HOME/.agents/skills/preflight-32"
```

**[Claude Code](https://code.claude.com/docs/en/skills)**

```sh
git clone https://github.com/viky8090/preflight-32.git "$HOME/.claude/skills/preflight-32"
```

Alternatively, download the [ZIP](https://github.com/viky8090/preflight-32/archive/refs/heads/main.zip) and place the extracted folder in the corresponding skills directory. Name the folder `preflight-32` with `SKILL.md` directly inside it. Start a new session in your application project.

The skill consists of Markdown instructions and optional Codex display metadata. It has no runtime dependencies of its own. Running your project's tests still requires its usual tools and an appropriate test environment.

## What it checks

| Area | IDs | Examples |
| --- | --- | --- |
| Performance | 1–7 | Stale cache entries, search races, oversized images, pagination gaps, N+1 queries |
| User experience | 8–13 | Pending updates, moving buttons, keyboard access, empty states, interrupted navigation |
| Security | 14–19 | Password migrations, leaked secrets, tenant isolation, SQL binding, rate limits, session expiry |
| Scale | 20–25 | Connection budgets, worker crashes, shared state, draining, circuit breakers, duplicate charges |
| Reliability | 26–32 | Restores, logs, tracing, deadlines, integration tests, rollback compatibility, p95 latency |

The numbers are stable references. The skill prioritizes security, data recovery and critical transactions before optional infrastructure. Each prompt covers investigation, implementation, a concrete test and the evidence needed to accept the result.

## Reading a review

Each finding gets a status of **Verified**, **Gap**, **Unknown**, **Deferred** or **N/A**. The agent distinguishes observations from proposed tests and explains the scope of a pass.

For example, a nightly backup schedule can be verified in configuration while recovery remains **Unknown**. Check #26 asks for an isolated restore, an integrity check and a comparison against the team's recovery objectives.

A review supports a release decision. It cannot guarantee that a deployment is safe.

## Credits and license

The original 32 topics were inspired by [@samajhgaya.tech’s Reel](https://www.instagram.com/reel/DhVvJr-RRra/). The expanded engineering prompts and verification guidance are licensed under the [MIT License](LICENSE). The source video is not distributed here.
