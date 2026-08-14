# RUN_LOG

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
