# Rescue Scanner

**Find what will break your AI-generated Next.js + Supabase app — before a user does.**

Apps built with AI assistants ship with a predictable set of holes: a service key reachable from the browser, a table with no row-level security, a route handler that trusts its input, a deploy pointing at `localhost`. Rescue Scanner reads the repository and reports each one — file, line, evidence, and a suggested patch — in seconds, with no keys and no network access.

[**Live report demo**](https://fishraposo.github.io/rescue-scanner/) · [Rules and blind spots](docs/RULES.md) · [Real-world case study](https://fishraposo.github.io/projects/rescue-scanner-case-study.html) · [Engineering record](docs/CASE_STUDY.md)

![Rescue Scanner report over a deliberately broken fixture app](docs/images/portfolio/cover.png)

## Run it on a repo

```sh
npm ci
npm run scan -- fixtures/bad-app     # 14 findings, exit 2
npm run scan -- fixtures/clean-app   # 0 findings, exit 0
npm run scan -- /path/to/your-repo --format html --out report.html
npm run scan -- /path/to/your-repo --fail-on medium   # CI gate
```

Node 24+ and npm. No build step, no API keys, no network — it reads source files and nothing else.

## What it finds

| Rule | Severity | What triggers it |
|---|---|---|
| `server-secret-in-client` | high | `NEXT_PUBLIC_*` on a secret-shaped name; a secret env read inside a `"use client"` file |
| `missing-rls` | high | `CREATE TABLE` in a Supabase migration with no `ENABLE ROW LEVEL SECURITY`; any `USING (true)` policy |
| `boundary-leak` | high | a client component importing `fs`, `next/headers`, a database client or `server-only` |
| `unsafe-api-route` | medium | a mutating handler reading `request.json()`/`formData()` with no recognizable validator |
| `missing-auth-check` | medium | a page or route under `dashboard`, `admin`, `account`, `settings`, `profile` with no auth call |
| `deploy-misconfig` | medium | a `localhost` or plain `http://` URL literal in product code |
| `env-misconfig` | low | a `process.env` key used in code but missing from `.env.example` |
| `missing-test` | low | a route handler with no same-named test file anywhere in the repo |

Each rule documents what it *cannot* see. Each ships with a planted-defect fixture and its remediated twin, so a false positive shows up as a failing test rather than a surprise in your report.

## Proof, not a demo

The scanner has been run against **six real public repositories**, not only fixtures. On [agenttrace](https://github.com/FishRaposo/agenttrace) it found a genuine defect — five environment variables read by the dashboard but never documented in `.env.example` — fixed in commit `be04ffe`. The same run surfaced its own false positives, recorded next to the fix in [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md).

On the bundled fixtures: `bad-app` produces **14 findings** across all eight rules; `clean-app` is the same app remediated and returns **zero**.

## What you get

- A ranked report: severity, file, line, evidence and a patch per finding.
- A static HTML export — readable offline, attachable to a review.
- JSON output for CI or for feeding other tools.
- An exit code that means something: `0` clean, `2` at or above your threshold.

## Scope

Rescue Scanner is a source-level engineering review. It does not probe, scan or send requests to a running deployment; it cannot see your database; it is not a penetration test or a security certification. Findings are heuristics over source text — it can miss a real defect and it can flag safe code. Every blind spot is listed per rule.

## Verify it yourself

```sh
python scripts/verify.py --e2e   # typecheck, lint, vitest, demo export, Playwright + axe
```

CI runs the same suite on every push.

## Stack

TypeScript · Node 24 · vitest · Playwright + axe. The scanner core is ~600 lines with no runtime dependencies: `types`, `walk`, `rules`, `scan`, `report`, `cli`.

## Part of the stack

[Client Portal](https://github.com/FishRaposo/client-portal) — multi-tenant RLS demo · [Deploy Doctor](https://github.com/FishRaposo/deploy-doctor) — reads the failed build · [Docs Answer](https://github.com/FishRaposo/docs-answer) — cited answers with refusals · [Triage Agent](https://github.com/FishRaposo/triage-agent) — approval-gated workflow · [Fix Bench](https://github.com/FishRaposo/fix-bench) — bug-fix benchmark

## License

MIT © Vinícius Raposo · [More work](https://fishraposo.github.io) · Available for repository audits.
