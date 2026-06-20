# Academic Research Skills — Cowork edition (geography & political-economy build)

**Repository:** https://github.com/dabraju/Loop-Engineering-for-Academic-Research

A transform of **ARS v3.12.0** (a Claude Code plugin by Cheng-I Wu, CC-BY-NC-4.0) into
**Claude Cowork skills**, extended for human geography, urban geography, political
economy, political ecology, southern urbanism, and critical infrastructure studies.

## Version and provenance
This local Cowork port tracks **upstream ARS v3.12.0**. The per-skill `Skill Version` values in each
`SKILL.md` footer (deep-research 2.9.4, academic-paper 3.2.0, academic-paper-reviewer 1.10.0,
academic-pipeline 3.12.0) are each skill's **own upstream semver — provenance, not a package
version**, and are expected to differ from one another. Local modifications on top of the port are
logged in the project `STATE.md` and the dated `AUDIT_*` reports (2026-06: dead-weight archiving and
loop-engineering harmonization), not by bumping these upstream numbers. The 2026-06-20 archiving moved
the three overridden skills' `references/`/`templates/`/`examples/` to `_Archive/acadres_overridden/`;
see each overridden `SKILL.md` status banner for path resolution.

## What this is
The full ten-stage research-to-publication cycle — research → write → integrity → review
→ revise → re-review → re-revise → final integrity → finalize → process summary — run by
four skills and a 38-agent ensemble, with two integrity gates and human checkpoints. The
operating core is preserved verbatim from ARS; only the invocation layer is rebuilt for
Cowork, and a geography/political-economy domain layer is added.

How the cycle is operated as a *loop* — when to automate, the maker/checker gate, the
build-it-right guardrails, and how to run it on a budget — is set out in
`skills/shared/loop_engineering_doctrine.md` (added 2026-06, harmonizing the @0xCodez
loop-engineering roadmap with the @alex_prompter cost-discipline plays).

## Package layout
```
acadres-cowork/
├── README.md                     ← this file (item g)
├── AUDIT-AND-PARITY.md           ← items a, e, f
├── DEPLOY-IN-COWORK.md           ← item h
├── INSTRUCTIONS-KERNEL.md        ← paste into the Cowork project Instructions
├── skills/
│   ├── deep-research/            ← Stage 1  (SKILL.md + agents/ references/ templates/)
│   ├── academic-paper/           ← Stages 2/4  (writing + revision)
│   ├── academic-paper-reviewer/  ← Stage 3  (peer review)
│   ├── academic-pipeline/        ← orchestrator (all stages)
│   ├── shared/                   ← contracts, protocols, ROUTING.md, + geography_domain_profiles.md
│   └── COMMANDS.md               ← slash-command → phrase map
└── tools/                        ← runnable integrity/citation scripts (+ README)
```

## What changed from the source
- **Invocation:** slash commands → natural-language phrases; env-var flags → spoken
  toggles; `.claude/` hooks → runnable `tools/`; routing note rebundled.
- **Domain (b/c):** six new evidence profiles + venues + frameworks + RQ patterns +
  review criteria for geography and its critical-theory cognates.
- **Dropped:** dev-only infrastructure (CI, tests, evals, design docs, i18n) — see
  AUDIT-AND-PARITY.md for the full list and the parity proof.

## Attribution & licence
Derivative of Academic Research Skills (github.com/Imbad0202/academic-research-skills),
**CC-BY-NC-4.0**. Non-commercial use; retain attribution. This transform adds a domain
layer and a Cowork invocation layer; all original workflow content remains the author's.
