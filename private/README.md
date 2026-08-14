# private/

Real personal data goes here, never in a tracked file. For this project that means:

- `skills-profile.json` — a flat JSON array of skill labels you have real evidence
  for (shipped projects, work history, coursework). Same shape as the committed
  example at `data/examples/skill-demand/example-profile.json`.
- `real-postings/*.json` — real postings pulled via `npm run fetch-postings`
  (see root `README.md`). Real, live company data — never committed, even
  though the postings themselves are public.

Everything in this directory except this README is gitignored. `npm run doctor`
fails the run if a private path other than this README is ever git-tracked.

Pass your real profile to the script with:

```bash
npm run skill-demand -- <postings.json> --profile private/skills-profile.json
```
