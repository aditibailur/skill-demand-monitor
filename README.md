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

## Read first

- `SNICKERDOODLE.md` — the governance contract this project inherits.
- `DOMAIN.md` — this project's index and layout.
- `recipes/skill-demand-monitor.md` — the AI recipe (what should happen).
- `recipes/skill-demand-monitor.card.md` — the human card (what it can/can't verify).
