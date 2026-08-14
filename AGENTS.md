# Agent Instructions

## Governance

Read `SNICKERDOODLE.md` (the constitution — principles, the verification stack, the
recipe lifecycle, the logging rules) and `DOMAIN.md` (this project's index) before
acting. If any file conflicts with `SNICKERDOODLE.md`, `SNICKERDOODLE.md` governs and
the conflict is a bug — log it in `logs/RUN_LOG.md`.

The contract in brief (`SNICKERDOODLE.md` governs in full):

1. Verified local data before external lookup; stored scripts before ad-hoc code.
2. Never invent a count, rate, or confidence; label model judgments as judgments.
3. Gates are hard stops cleared by a named human and logged.
4. Machines verify conformance; humans verify adequacy.
5. Log meaningful runs, blockers, and artifacts in `logs/RUN_LOG.md`.

## This project's scope

This repository holds one contribution: promoting `recipes/skill-demand-monitor.md`
from the upstream Reallocation Engine (DRAFT, unimplemented) to RUNNABLE. It is
deliberately small — do not add unrelated components (funding detectors, ATS
connectors, visa gates) here. If a task needs those, it belongs in the upstream
engine's own repository, not this one.

## Personal data — read locally, never commit

A real skills profile (what skills a person already has evidence for) is personal
career data. It lives in `private/` (gitignored except its README). Read it locally
to run the script against a real profile, but never copy, paraphrase, or commit its
contents into a tracked file, report, or log. `npm run doctor` enforces this with a
git-tracked-path check.

## Conformance before done

Run `npm run verify` (JSON/JS well-formedness) and `npm run doctor` (environment +
privacy-leak check) before declaring any work complete or opening a PR.

## Reporting completion

Before reporting a task complete, state: files changed; scripts checked; the real
terminal output of any run; and any unverified assumptions or remaining risks. No
silent done.
