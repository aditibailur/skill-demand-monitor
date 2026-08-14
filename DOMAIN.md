# DOMAIN — Skill-Demand Monitor

This is a Snickerdoodle domain (see `SNICKERDOODLE.md`, the domain-agnostic
constitution this project inherits unmodified). This file is the project-specific
index: what this repository is, what is runnable today, and where to start.

## What this is

A standalone capstone contribution built on top of **The Reallocation Engine**
(github.com/nikbearbrown/the-reallocation-engine), an evidence-first job-search
system for international students and early-career technical workers. That engine
ships a DRAFT recipe, `recipes/skill-demand-monitor.md`, with eleven open `[TODO]`s
and no implementation behind it: infer which tools/skills/frameworks are actually
appearing across job postings, so a student can see real demand signal instead of
guessing what to study next. This repository promotes that recipe from DRAFT to
RUNNABLE with a real, working script.

This is **not** a fork of the engine and does not attempt to replicate its full
scope (SEC Form D funding, DOL/H-1B sponsorship, ATS liveness, BLS/O*NET role
quality, visa-timeline gating). It borrows only what this one contribution needs:
the governance contract (`SNICKERDOODLE.md`), the conformance tooling
(`scripts/conformance.mjs`, `scripts/doctor.mjs`), and the recipe/report
conventions (`recipes/README.md`, `docs/labor-separation.md`).

## Layout

```
scripts/score/skill-demand-monitor.mjs       the contribution — postings in, ranked skill-demand signal out
scripts/score/skill-demand-monitor.test.mjs  verification harness (gate-behavior + break-attempt cases)
scripts/score/taxonomy/                      versioned, human-curated skill taxonomy
scripts/conformance.mjs, scripts/doctor.mjs  borrowed conformance tooling (npm run verify / doctor)
recipes/skill-demand-monitor.md              the AI recipe (nine required sections)
recipes/skill-demand-monitor.card.md         the human card (purpose, failure modes, dependencies)
data/examples/skill-demand/                  synthetic-but-realistic example postings + profile
reports/generated/                           Markdown reports from real runs land here
logs/RUN_LOG.md                              run log (per SNICKERDOODLE logging rules)
private/                                     real personal data (a real skills profile) — gitignored
```

## Runnable today

```bash
npm install                      # no external deps; this just links scripts
npm run verify                   # conformance: JSON/JS well-formed
npm run doctor                   # environment + privacy-leak check
npm run skill-demand:test        # verification harness (gate-behavior cases)
npm run skill-demand -- data/examples/skill-demand/example-postings.json \
  --role-filter "ai engineer" --profile data/examples/skill-demand/example-profile.json \
  --out-dir reports/generated --md reports/generated/skill-demand-demo.md
```

## Known limitations (see `recipes/skill-demand-monitor.card.md` for the full list)

- The skill taxonomy is human-curated and dated — it does not auto-discover new
  tools/frameworks. Treat a "0 mentions" result for something you know is common
  as a taxonomy gap, not a verified absence.
- No real, committed posting-text dataset exists in this repo — real postings
  belong in `private/`, gitignored (see `private/README.md`). The example
  fixture is synthetic-but-realistic, built to the same unified job-record schema
  the upstream engine's ATS pipeline uses.
- **Real run, 2026-08-14** (`logs/RUN_LOG.md`): pulled 1,702 real, live postings
  from Anthropic, Databricks (Greenhouse) and Palantir (Lever) via the upstream
  engine's own production scrapers. Use `python3 -m scrapers.greenhouse.scraper`
  / `scrapers.lever.scraper` from `the-reallocation-engine/scripts/ats/` to get
  real data — the JS `ats:scan` pipeline does **not** capture `description_text`
  at all and cannot feed this tool. Even the Python scrapers vary by source: the
  Greenhouse scraper never populates `description_text` (a bug in that scraper,
  not this tool), so 1,437 of the 1,702 real postings were correctly rejected by
  the schema gate. Only Lever-sourced postings were usable in that run.
