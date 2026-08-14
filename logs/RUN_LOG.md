# RUN_LOG

## 2026-08-14 — brought the ATS scrapers in-repo (scope decision, logged)

- **By:** Aditi Bailur

Previously, getting real postings required a second repo
(`the-reallocation-engine`) checked out on disk and manually `cd`-ing into its
`scripts/ats/` to run the Python scrapers, then combining their output by
hand. Chose to copy the scraper stack into this repo instead of writing a
cross-repo wrapper, after weighing the tradeoff explicitly:

- **Copy in (chosen):** self-contained, no dependency on the other repo
  existing on disk. Cost: duplicates code that isn't this contribution's own
  work, and will silently drift if upstream fixes it (e.g. the
  `description_text` bug documented in `scripts/ats/README.md`).
- **Wrapper calling out to the other repo (not chosen):** no duplication, but
  requires the sibling repo to exist at a known path.

**What was copied, verbatim, from `github.com/nikbearbrown/the-reallocation-engine`:**
`scripts/ats/scrapers/{common,greenhouse,lever}/` (the Greenhouse and Lever
production scrapers plus their shared utilities). Not this project's own
work — provenance and the known Greenhouse `description_text` limitation are
documented in `scripts/ats/README.md`, not hidden.

**What's new, actually written for this project:** `scripts/ats/fetch-real-postings.py`
— combines multiple companies' scrapes into one file matching
skill-demand-monitor's input schema, in one command instead of three manual
steps. Wired into `package.json` as `npm run fetch-postings`.

**Verified:** re-ran the copied Lever scraper standalone from its new location
against Palantir — 265 real jobs, matching the original location's earlier
result exactly. Ran `fetch-real-postings.py` against Anthropic (Greenhouse)
and Palantir (Lever) combined, piped straight into `skill-demand-monitor.mjs`
end-to-end from within this repo — ranked correctly, `low_coverage: true` as
expected given the mix. `npm run verify`/`doctor`/`skill-demand:test` all
still pass (30 files now conform, up from 16 — 13 new `.py` files). Cleaned
up `__pycache__/` directories the Python runs created before committing;
added `__pycache__/` and `*.pyc` to `.gitignore`.

**The core contribution's boundary is unchanged:** `skill-demand-monitor.mjs`
itself still does not scrape — it only reports on postings it's given. The
scraper copy is local convenience tooling bundled in the same repo, not a
change to what the promoted recipe does or claims.

## 2026-08-14 — first real run against live postings; a real bug found and fixed

- **Recipe:** `recipes/skill-demand-monitor.md` v1.0.0
- **By:** Aditi Bailur

### What this run was

The 2026-08-14 RUNNABLE-SAMPLE entry below only ran against the synthetic
example fixture. This entry is the first run against **real, live-scraped**
postings — the natural next step that entry's own "Open issues" section named.

### Commands run (real, against real network calls)

```
cd the-reallocation-engine/scripts/ats
python3 -m scrapers.greenhouse.scraper "Anthropic" -o /tmp/real-ats-pull/greenhouse
python3 -m scrapers.greenhouse.scraper "Scale AI" -o /tmp/real-ats-pull/greenhouse
python3 -m scrapers.greenhouse.scraper "Databricks" -o /tmp/real-ats-pull/greenhouse
python3 -m scrapers.lever.scraper "Palantir" -o /tmp/real-ats-pull/lever
# (also tried, correctly reported not_found, not an error: Perplexity, Ramp,
#  Notion on Greenhouse; Netflix, Figma, Reddit, Attentive on Lever)

# combined all four companies' normalized_jobs.json into one file (1,702 records),
# saved to private/real-postings/2026-08-14-combined.json — gitignored, not committed

node scripts/score/skill-demand-monitor.mjs private/real-postings/2026-08-14-combined.json \
  --out-dir reports/generated --md reports/generated/real-run-1-unfiltered.md

node scripts/score/skill-demand-monitor.mjs private/real-postings/2026-08-14-combined.json \
  --role-filter "ai engineer" --out-dir reports/generated --md reports/generated/real-run-2-ai-engineer-halted.md

node scripts/score/skill-demand-monitor.mjs private/real-postings/2026-08-14-combined.json \
  --role-filter "software engineer" --out-dir reports/generated --md reports/generated/real-run-3-broader-filter.md
```

### Output (real numbers)

- **1,702 real postings ingested** from 4 real companies (Anthropic 424,
  Databricks 800, Scale AI 213 via Greenhouse; Palantir 265 via Lever).
- **Schema gate: 265 valid, 1,437 rejected**, all `missing_description_text` —
  see "Gaps hit" below for why.
- **Unfiltered run:** 265 candidates, ranked, `low_coverage: true` (72% of
  Palantir's real postings matched zero taxonomy skills — expected, since
  Palantir's real listings skew infrastructure/defense, not AI-application
  work this taxonomy was built for). Top real skill: Kubernetes, 20/265 (8%).
- **`--role-filter "ai engineer"`:** only 2 real matches (both "Forward
  Deployed AI Engineer") → `insufficient_sample`, correctly halted, no ranking.
- **`--role-filter "software engineer"`** (broader, real-world title): 98 real
  candidates, ranked, still `low_coverage: true`.

### Plausibility audit

Do the real numbers make sense before trusting them? Yes: Palantir's real job
board is dominated by backend/infrastructure/defense-sector engineering roles,
not foundation-model application work, so a low match rate against an
AI-engineering-specific taxonomy (72% zero-hit) is exactly what you'd expect —
not a sign the tool is broken. Kubernetes leading a defense-contractor's real
engineering postings is plausible on its face.

### Deliberate break attempt — found and fixed a real bug

Tried to force a ranking out of the 2 real "ai engineer" postings by lowering
the gate: `--min-sample 2`. It worked exactly as feared:

- The "In short" headline said, verbatim: **"2 of 1702 postings matched 'ai
  engineer' — enough data to trust this ranking."** — an unconditional claim
  that fired regardless of whether the sample-size floor had been manually
  gutted to force a pass.
- The "Technical detail: gates" table printed **`pass (2 ≥ 20)`** — a
  mathematically false statement, since the actual comparison used the
  overridden value (2), not the hardcoded default (20) the table displayed.

This is exactly the "ran, looked reasonable, and was wrong in exactly the way
fluency hides" failure this project exists to prevent, discovered by trying to
break my own contribution, not by a reviewer catching it later.

**Fixed in `scripts/score/skill-demand-monitor.mjs`:** the actual `--min-sample`
value used is now threaded through as `result.min_sample_used` and referenced
everywhere instead of the hardcoded `CONFIG.min_sample` default; the headline
no longer claims "enough data to trust this ranking" (replaced with the more
precise "clears the sample-size floor"); and a new `min_sample_overridden_below_default`
flag prints an explicit, loud caution whenever `--min-sample` is set below the
tool's own default. Re-ran the break attempt after the fix: the gates table now
correctly reads `pass (2 ≥ 2)`, and the headline reads "Caution: the
sample-size floor was manually lowered to 2 (tool default: 20) — treat this
ranking with much less confidence than 'cleared the gate' implies." All 4
existing verification-harness cases still pass unchanged. Regenerated every
committed report (synthetic and real) to reflect the fixed wording.

### Gaps hit

1. **A real, upstream data-quality gap, correctly caught, not silently
   absorbed.** The upstream engine's own production Greenhouse scraper
   (`scrapers/greenhouse/scraper.py`, `normalize_job()`) hardcodes
   `description_text: ""` unconditionally — it never populates the field
   regardless of what the Greenhouse API returns. This is a limitation in that
   scraper (out of scope for this contribution to fix), not in
   skill-demand-monitor. The schema gate did exactly its job: 1,437 of 1,702
   real postings were rejected with a named reason instead of being ranked on
   titles alone. Only Lever-sourced real data (Palantir) was usable.
2. **The JS `ats:scan` pipeline cannot feed this tool at all** — its provider
   layer (`scripts/ats/providers/*.mjs`) only captures `title`/`url`/`company`/
   `location`, never `description_text`. Real data for this tool must come from
   the Python production scrapers specifically.
3. **The min-sample override bug**, described above — found and fixed.

### What the machine could not know

- Why Greenhouse-sourced postings arrived empty — the schema gate detected
  *that* 1,437 records were unusable, not *why* the upstream scraper never
  populates the field. Diagnosing that required reading the scraper's source.
- Whether Palantir's real 72% zero-hit rate reflects a genuinely mismatched
  taxonomy for this company, or whether Palantir's true AI-engineering
  postings exist but are titled/worded in ways this taxonomy doesn't catch —
  the coverage gate flags the uncertainty; it cannot resolve it.

### Open issues

- Real postings from a company that actually uses "AI Engineer" as a common
  title (rather than the rare "Forward Deployed AI Engineer") would make a
  more compelling real ranked-list demo than the current mostly-halted/broad
  results. Worth trying a handful of AI-native startups' Greenhouse/Lever
  boards specifically, description-text availability permitting.
- Real evidence artifacts (`reports/generated/real-run-*`) show real, public
  company names and real public job-posting URLs — no personal data, but this
  is the repo's first committed evidence built from a real, named company
  rather than a fictional one, worth being aware of when this is shown to
  others.

## 2026-08-14 — skill-demand-monitor promoted DRAFT → RUNNABLE-SAMPLE

- **Recipe:** `recipes/skill-demand-monitor.md` v1.0.0
- **By:** Aditi Bailur

### Steps completed
- [x] Wrote `scripts/score/taxonomy/ai-engineering-skills.json` — 36 skills, 63 patterns, human-curated, versioned.
- [x] Wrote `scripts/score/skill-demand-monitor.mjs` — 4 phase gates (schema, role-filter, sample-size, taxonomy-coverage), JSON + Markdown output, zero network calls.
- [x] Wrote `scripts/score/skill-demand-monitor.test.mjs` — 4 black-box verification cases against the real CLI.
- [x] Wrote `data/examples/skill-demand/example-postings.json` (28 synthetic postings, 22 designed to match an "ai engineer" role filter) and `example-profile.json`.
- [x] Rewrote `recipes/skill-demand-monitor.md` (9 required sections, real verbatim commands) and wrote `recipes/skill-demand-monitor.card.md` (first `.card.md` in this lineage, 5 failure modes).
- [x] Fixed a real bug caught during testing: the Markdown report printed a false `pass (0 ≥ 20)` on the Sample-size gate row even when the Role-filter gate had already halted the run first — now renders `not reached` in that case.
- [x] Adapted borrowed `scripts/doctor.mjs` to exempt `*.card.md` files from its recipe-lifecycle-frontmatter scan (that file type didn't exist anywhere in the source repo when `doctor.mjs` was written).

### Commands run (real, against real data)

```
npm run skill-demand:test
npm run skill-demand -- data/examples/skill-demand/example-postings.json \
  --role-filter "ai engineer" --profile data/examples/skill-demand/example-profile.json \
  --out-dir reports/generated --md reports/generated/skill-demand-demo.md
npm run verify
npm run doctor
```

### Output
- `reports/generated/skill-demand-demo.json` + `.md` — real run: 28 postings ingested → 28 valid (0 rejects) → 22 candidates after the "ai engineer" role filter → **ranked**, 21 skills found, `low_coverage: false`. Top result: Python, 22/22 postings (100%), 0 profile evidence gap; AWS and Docker tied at 14/22 (64%); OpenAI API, prompt engineering, and vector database databases cluster around 45-50%.
- `npm run skill-demand:test` — 4/4 cases pass.
- `npm run verify` — 13 files conform (7 md, 4 js, 2 json).
- `npm run doctor` — environment runnable, 1/1 recipes carry lifecycle frontmatter, 0 TODO mismatches, no private/PII paths tracked.

### Verified signals
- Every skill count in the demo output traces to specific `job_id`s in `example-postings.json` — spot-checked Python (22/22, by design every AI Engineer posting in the fixture mentions it) and Kafka (1/22, `sd-011` only) against the source file by hand.
- The role-filter gate correctly excluded `sd-023` ("Machine Learning Engineer") — confirms the tool distinguishes "AI Engineer" from the broader "ML Engineering" category, per the original design intent.
- Gate boundary is inclusive with no off-by-one: `--min-sample 22` (== candidate count) passes; `--min-sample 23` halts.

### Inferred / proposed signals
- None — this tool makes no model-judgment calls. The one "soft" output (`has_evidence` from `--profile`) is a deterministic set-membership check, not an inference.

### Gaps hit (deliberate break attempts)
1. **Boundary check (pass):** `--min-sample` boundary is inclusive, confirmed above — no false pass/fail at the edge.
2. **Punctuation variant (real limitation found):** filtering on `"AI-Engineer"` (hyphen) instead of `"ai engineer"` (space) does not match the synonym table and falls through to a literal substring check, which finds zero postings and correctly **halts** (`role_filter_matched_nothing`) rather than silently matching the wrong set. Fails closed, not open — but it is a real usability rough edge: the matcher does not normalize punctuation, so a user must spell the filter close to how titles are written. Documented in `recipes/skill-demand-monitor.card.md`; not yet fixed.
3. **Taxonomy-coverage gate (real, by construction):** a 25-posting fixture built entirely from non-taxonomy filler text correctly set `low_coverage: true` with `zero_hit_rate: 1.0` and an empty skill list — the gate does not fabricate a ranking from nothing.

### What the machine could not know
- Whether a mentioned skill is actually required to do the job, or padding in the posting text (Failure Mode 3 — inflation is real and this tool cannot distinguish it from genuine need).
- Whether the 36-skill taxonomy is adequate for a role/company mix outside AI/ML engineering, or has already gone stale for AI/ML engineering itself — it is dated `2026-08-14` and will not know about anything released after that without a human edit.
- Which of the 21 ranked skills is worth a given person's limited study time — that call is explicitly left to the human reading the report, not computed.

### Did not test
- A postings file large enough to stress-test performance (fixture is 28 records).
- Non-English posting text.
- The `--taxonomy` override flag (only the default taxonomy path was exercised).

### Open issues
- No real, live-scraped postings dataset has been run through this tool yet — only the synthetic example fixture. A first real run against actual ATS-scan output is the natural next step and would be the honest basis for a `RUNNABLE-LIVE` promotion.
