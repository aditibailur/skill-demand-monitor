# ATS Scrapers — copied from upstream

`scrapers/` (Greenhouse and Lever, plus shared `scrapers/common/` utilities:
normalize, retry, rate_limiter, schema_validator, config, logger) is copied
verbatim from `github.com/nikbearbrown/the-reallocation-engine`'s
`scripts/ats/scrapers/`, where it is the tested, production ATS scraper stack.
It is **not original work of this project** — it exists here purely so a
real-postings pull doesn't require a second repo checked out on disk. If
upstream fixes or extends these scrapers, this copy will drift and needs to
be re-synced by hand.

**Known limitation, copied as-is (see `logs/RUN_LOG.md`, 2026-08-14):** the
Greenhouse scraper's `normalize_job()` hardcodes `description_text: ""`
unconditionally — it never populates the field regardless of the Greenhouse
API response. skill-demand-monitor's schema gate correctly rejects those
records rather than ranking on titles alone, but real Greenhouse-sourced
companies will mostly fail to produce usable input through this path. Lever
postings are unaffected — Lever's scraper populates `description_text`
correctly.

## Usage

Run from this directory so the `scrapers` package imports cleanly:

```bash
cd scripts/ats
python3 -m scrapers.greenhouse.scraper "Databricks, Inc." -o ../../private/real-postings/greenhouse
python3 -m scrapers.lever.scraper "Palantir" -o ../../private/real-postings/lever
```

Each matched company writes `normalized_jobs.json` (already in
skill-demand-monitor's expected schema), `jobs.json` (raw), and
`metadata.json` to its own subdirectory.

Or use `fetch-real-postings.py` to fetch multiple companies and combine them
into one file in a single step — see the root `README.md`.

## Dependencies

```bash
pip install -r requirements.txt
```

Only `requests` is actually used by these two scrapers; the shared
`scrapers/common/` utilities are pure standard library.
