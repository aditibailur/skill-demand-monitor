# Skill-Demand Monitor

A capstone contribution built on top of [The Reallocation Engine](https://github.com/nikbearbrown/the-reallocation-engine),
an evidence-first job-search system for international students and early-career
technical workers.

## The gap this closes

The upstream engine ships a DRAFT recipe, `recipes/skill-demand-monitor.md`, with
eleven open `[TODO]`s and zero implementation: infer which tools, platforms, and
skills are actually appearing in job postings, so a student can see real demand
signal instead of guessing what to study next. This repository promotes that recipe
from DRAFT to RUNNABLE with a real script, a verification harness, and a two-customer
recipe/card pair — the pattern this contribution establishes for the first time in
this lineage (no `.card.md` exists anywhere upstream yet).

## What it does

Given a set of job postings (the same unified job-record schema the upstream
engine's ATS pipeline already uses), it deterministically matches posting text
against a versioned skill taxonomy and produces a ranked, evidence-linked
frequency signal — every count traces back to the specific postings that produced
it. It is a signal about what employers *mention*, not a verified fact about what a
job *needs* — see `recipes/skill-demand-monitor.card.md` for the full boundary and
five named failure modes.

It never calls an external API or an LLM — pure local text matching against a
human-curated taxonomy — so every run is zero-token and fully reproducible.

## Quick start

```bash
npm install
npm run verify                      # conformance: JSON/JS well-formed
npm run doctor                      # environment + privacy-leak check
npm run skill-demand:test           # verification harness (gate-behavior cases)
npm run skill-demand -- data/examples/skill-demand/example-postings.json \
  --role-filter "ai engineer" --profile data/examples/skill-demand/example-profile.json \
  --out-dir reports/generated --md reports/generated/skill-demand-demo.md
```

## Using real data

The command above runs against a synthetic example fixture. To run against
real, live postings instead, one command does both steps (fetch + rank):

```bash
pip install -r scripts/ats/requirements.txt
npm run demo:real                                         # default companies, unfiltered
npm run demo:real -- --role-filter "ai engineer"          # extra flags pass through to skill-demand
```

Edit `GREENHOUSE_COMPANIES` / `LEVER_COMPANIES` at the top of
`scripts/run-real-demo.sh` to try different real companies. Or run the two
steps yourself for full control over company lists and output paths:

```bash
npm run fetch-postings -- --greenhouse "Anthropic" --lever "Palantir" \
  -o private/real-postings/my-run.json
npm run skill-demand -- private/real-postings/my-run.json \
  --out-dir reports/generated --md reports/generated/my-real-run.md
```

`fetch-postings` wraps a copy of the upstream engine's own Greenhouse/Lever
scrapers (see `scripts/ats/README.md` for provenance and a known limitation:
Greenhouse-sourced postings currently arrive with no description text and
will mostly be rejected by the schema gate — that's a bug in the upstream
scraper, not this tool). Real scraped postings are never committed — they
land in `private/`, which is gitignored.

## Read first

- `SNICKERDOODLE.md` — the governance contract this project inherits.
- `DOMAIN.md` — this project's index and layout.
- `recipes/skill-demand-monitor.md` — the AI recipe (what should happen).
- `recipes/skill-demand-monitor.card.md` — the human card (what it can/can't verify).
- `scripts/ats/README.md` — provenance and limitations of the copied scrapers.
