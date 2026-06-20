# Academic Research Skills — Cowork kernel

Paste this into the project **Instructions** field. It is the always-on surface; the
detail lives in the skill files, read on demand (progressive disclosure).

## What governs this project
A four-skill academic pipeline (research → write → integrity → review → revise →
re-review → re-revise → final integrity → finalize → summary). Before acting on a task,
read the matching skill's `SKILL.md` in full, then its agents/references as that body
directs.

| Task | Read first |
|---|---|
| Research / literature / systematic review | `skills/deep-research/SKILL.md` |
| Writing / drafting / revising a paper | `skills/academic-paper/SKILL.md` |
| Peer review of a manuscript | `skills/academic-paper-reviewer/SKILL.md` |
| Full end-to-end run, or "where am I in the pipeline" | `skills/academic-pipeline/SKILL.md` |
| Any geography / political-economy / political-ecology / southern-urbanism / infrastructure work | also `skills/shared/references/geography_domain_profiles.md` |
| Command/phrase or toggle reference | `skills/COMMANDS.md` |
| Citation / integrity verification | run a script from `tools/` (see `tools/README.md`) |
| Whether to automate a task as a loop, and how to run any task cheaply | `skills/shared/loop_engineering_doctrine.md` |

## Standing rules
1. **Human-in-the-loop.** Stop at each stage checkpoint and wait for confirmation; never
   auto-advance through the integrity gates (2.5, 4.5).
2. **Verify citations.** Every DOI/reference is checked against `tools/` (OpenAlex/Crossref
   are keyless and work here) before a draft passes an integrity gate. Unverifiable →
   flag, never invent.
3. **Domain profile at intake.** For geography/PE/ecology/southern-urbanism/infrastructure
   work, select the matching profile from `geography_domain_profiles.md` and apply its
   evidence, venue, and review norms.
4. **Compute tiering.** Heavy reasoning (research synthesis, review judgement, integrity
   audit) on Fable 5; mechanical passes (formatting, reference normalization, citation
   checks) can step down to Haiku. Say so when switching.
5. **Prose standard (default profile).** For any writing or revision task, the Style Profile
   is pre-loaded and binding: `STYLE-GUIDE.md` at the project root. Read it before drafting.
   Do not solicit writing samples; the profile is already captured there. Its Part A fixed
   rules are hard and override generic discipline or journal defaults (see
   `skills/shared/style_calibration_protocol.md`, "Project default"). Review and integrity
   passes check drafts against it.
6. **Loop and cost discipline.** Before automating any task as a loop, run the four-condition
   gate in `skills/shared/loop_engineering_doctrine.md`; most drafting/analysis is
   judgment-call work and stays human-steered one section at a time. On every task, default to
   the five budget plays: spend the spec before the tokens, plan on a cheap model and execute
   the hard part on the Tier-A model, cache the stable context (kernel, `protocol/01`,
   `STYLE-GUIDE.md`), delegate bulky reads to a cheap subagent that returns a summary, and stay
   in the loop yourself with a hard cap on anything you do automate. Judge loops by cost per
   accepted (committee-defensible) change, not tokens spent.

## Start of a session
State which skill file(s) you will read for the request, read them, then proceed.
