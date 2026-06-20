# Release notes — Academic Research Skills, Loop-Enriched (Amaravati build) v1.0.0

A public, **tooling-only** release of an Academic Research Skills suite for Claude, extended with a
loop-engineering doctrine and budget-first cost discipline.

**Repository:** https://github.com/dabraju/Loop-Engineering-for-Academic-Research — this Cowork
edition supersedes the earlier ARS-LE v1.0.0 in the same repository (same owner).

## What is in this release
- The four ARS skills (`deep-research`, `academic-paper`, `academic-paper-reviewer`,
  `academic-pipeline`), the `shared/` contracts, and the `tools/` citation/integrity scripts.
- The **loop-engineering layer**: `skills/shared/loop_engineering_doctrine.md` plus reusable
  templates in `skills/shared/loop_templates/` (LOOP_STATE, VISION, positionality).
- The Cowork kernel (`INSTRUCTIONS-KERNEL.md`) and deployment guide (`DEPLOY-IN-COWORK.md`).

## What is NOT in this release
- **No research data of any kind**: no transcripts, fieldwork notes, corpus, bibliographies, or
  chapter drafts. This is the tooling only.
- Project-level governance that is research-specific and intentionally excluded: `protocol/`,
  `STYLE-GUIDE.md`, and the `_SHARED/` glue (`run_integrity_gate.py`, `model_policy.md`). A few
  files reference these; see `ATTRIBUTION.md` → "Not included." Supply your own equivalents to run
  the gate/model routing standalone; the reusable scripts themselves are in `tools/`.

## License and attribution
**CC BY-NC 4.0** (non-commercial, attribution required). This is a derivative of ARS by
**Cheng-I Wu**. See `LICENSE`, `NOTICE.md`, and `ATTRIBUTION.md` for the full chain (ARS · ARS-LE ·
@0xCodez · @alex_prompter · Lu et al. 2026). The repo URL is set in `CITATION.cff`; replace the
author name there with your real name/ORCID if you prefer.

## Quick start
1. Read `INSTRUCTIONS-KERNEL.md` (the always-on surface) and `DEPLOY-IN-COWORK.md`.
2. For loop/automation/budget questions, read `skills/shared/loop_engineering_doctrine.md`.
3. Verify any citation through `tools/` before it enters a manuscript.
