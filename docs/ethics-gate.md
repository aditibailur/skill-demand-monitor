# Ethics Gate — skill-demand-monitor

Per SNICKERDOODLE Ch.16: if either check below fails, the run does not happen. Both
are shown passing here with real, pasted command output — not described.

## (a) Privacy

No file under `private/` (other than its own `README.md` scaffold) or `data/ats/`
is git-tracked. Real, pasted output:

```
$ git ls-files | grep -E "^private/|data/ats/"
private/README.md
```

Only the scaffold README is tracked — no real profile data. `data/ats/` doesn't
exist in this repo at all (this project has no ATS scraper; it only reads a
postings file a user supplies).

`npm run doctor`'s automated privacy check, real output:

```
$ npm run doctor
...
PRIVACY (no personal data committed)
  ✓ no private/PII paths are tracked
...
```

This check is not a manual claim — `scripts/doctor.mjs` runs `git ls-files` and
fails hard (`hardFail = true`, exit 1 under `--strict`) if anything under
`private/` or `data/ats/` is tracked, beyond scaffolding (READMEs, `.gitignore`,
`*.example.*`).

## (b) Honesty

Nothing this contribution generates misrepresents status or invents a metric.
Concretely, by design and verified in `skill-demand-monitor.test.mjs`:

- **A closed gate never gets papered over.** `insufficient_sample` and
  `role_filter_matched_nothing` both halt the run with **no** `skills` key in
  the JSON output at all — not an empty-looking table dressed up as a result.
  Verified by test case 1 (`assert.equal('skills' in result, false, ...)`).
- **Rejected records are counted, not dropped.** A posting missing a required
  field appears in `rejects[]` with a named reason; `total_postings_ingested`
  and `valid_count` never silently disagree with what actually happened.
  Verified by test case 3.
- **Low taxonomy coverage is flagged, not hidden.** `low_coverage: true` and a
  prominent Markdown warning fire whenever more than 40% of candidate postings
  match nothing — the tool does not present a thin, taxonomy-blind ranking as
  if it were comprehensive. Verified by test case 4.
- **No invented thresholds pretend to be verified statistics.** `min_sample`
  (20) and `coverage_floor` (40%) are both marked `[DEFINE]` in the script's
  own source comments and in `docs/verified-vs-inferred.md` — never presented
  as derived from a power calculation or an industry standard.
- **No priority/recommendation is fabricated.** The tool reports frequency and
  profile-evidence only. It never outputs a "learn this first" ranking — that
  would be a model-inference-shaped judgment call dressed as a fact. See
  `recipes/skill-demand-monitor.card.md`, failure mode 5.
- **The one real limitation found during testing is disclosed, not hidden.**
  A punctuation-variant role filter (`"AI-Engineer"` vs `"ai engineer"`) fails
  *closed* — it halts with zero matches rather than silently matching the
  wrong postings — but this rough edge is written up plainly in
  `logs/RUN_LOG.md` (2026-08-14 entry, "Gaps hit" §2) rather than left for a
  user to discover unwarned.

Both checks pass. This run may proceed.
