# Attribution and provenance (derivative work)

This package is a **derivative work**, released under **CC BY-NC 4.0** (non-commercial; attribution
required). It contains **tooling only** — skills, agents, references, templates, and the
loop-engineering doctrine. It contains **no research data, transcripts, fieldwork, or chapter
drafts** from any project that uses it.

## Lineage

1. **Base — Academic Research Skills (ARS) v3.12.0.** Author: **Cheng-I Wu** (`Imbad0202`).
   Upstream: https://github.com/Imbad0202/academic-research-skills · License: CC BY-NC 4.0.
   The four core skills (`deep-research`, `academic-paper`, `academic-paper-reviewer`,
   `academic-pipeline`), the `shared/` contracts, and the `tools/` citation/integrity scripts are
   ARS. Cheng-I Wu's copyright and `NOTICE.md` are preserved.

2. **Cowork port + geography/political-economy domain layer.** The ARS operating core was ported
   from Claude Code to Claude Cowork and extended for human geography, urban geography, political
   economy, political ecology, southern urbanism, and critical infrastructure studies.

3. **Loop-engineering layer (this build).** `skills/shared/loop_engineering_doctrine.md` and
   `skills/shared/loop_templates/` harmonize two practitioner sources, with concrete instruments
   adapted from this repository's own earlier release (ARS-LE v1.0.0):
   - **Loop-engineering structure:** @0xCodez, "Loop engineering: the 14-step roadmap from
     prompter to loop designer" (Deviatkin, 2026).
   - **Budget-first cost discipline:** @alex_prompter, "five plays I run instead of a loop" (2026).
   - **Concrete instruments** (LOOP_STATE / VISION / positionality templates, cache and
     tiered-routing tables, the corpus-scan + anonymization-HOLD pattern) adapted from
     **ARS-LE v1.0.0**, the earlier release of THIS repository
     (`dabraju/Loop-Engineering-for-Academic-Research`, CC BY-NC 4.0), itself a fork of ARS. Where
     ARS-LE v1.0.0 attributed the budget plays to an anonymous post, this build credits
     @alex_prompter, the source it was built from.
   - **AI-research failure-mode taxonomy:** Lu et al. (2026), *Nature* 651, 914–919.

## Use terms
- **Non-commercial only**, with attribution to Cheng-I Wu (ARS) and this build.
- If you reuse the loop instruments, also credit ARS-LE, @0xCodez, and @alex_prompter.
- Verify any citation in these files before it enters a manuscript; several references in the
  imported instruments are unverified and must pass a citation gate first.

## Not included (external references)
This build was extracted from a Cowork research project. A few files reference project-level
governance that is intentionally **not** shipped here because it is research-specific, not
shareable tooling: `protocol/`, `STYLE-GUIDE.md`, and the project's `_SHARED/` glue
(`run_integrity_gate.py`, `model_policy.md`). To run the integrity gate or model routing
standalone, supply your own equivalents; the reusable citation/integrity scripts themselves are
included under `tools/`.
