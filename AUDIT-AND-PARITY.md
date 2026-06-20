# ARS → Cowork: Audit, Transform, and Parity Report

Covers request items (a) source audit, (e) transformed-skills audit, and (f) capability
parity against the source.

---

## (a) Audit of the source repository

**What it is.** Academic Research Skills (ARS) v3.12.0 — a production-grade Claude Code
*plugin*, not a single skill. Four skills compose a ten-stage research-to-publication
pipeline, supported by a 38-agent ensemble, ~80 reference documents, 21 templates, 52
shared contracts/protocols, ~150 Python scripts, JSON-schema contracts, and an eval
harness. Authored by Cheng-I Wu; CC-BY-NC-4.0.

**Architecture (the full cycle).** RESEARCH → WRITE → **2.5 INTEGRITY gate** → REVIEW →
(revision coaching) → REVISE → RE-REVIEW → (residual coaching) → RE-REVISE → **4.5 FINAL
INTEGRITY gate** → FINALIZE → PROCESS SUMMARY. Two machine-verified integrity gates and
ten user-confirmation checkpoints; the design premise is human-in-the-loop, explicitly
positioned against fully-autonomous "AI scientist" failure modes (hallucinated citations,
methodology fabrication, frame-lock).

**Strengths.** Mature integrity engineering — three-layer citation anchors, an opt-in L3
claim-faithfulness audit, cross-model verification, a Material Passport that carries
provenance across stages. Genuine human-in-the-loop discipline. Strong separation of
concerns across skills. Multilingual. Honest self-documentation (it audits its own
false-negative/positive rates via a calibration mode).

**Weaknesses / findings.**
- **Claude Code coupling (High).** Slash commands, plugin marketplace, `.claude/` hooks,
  env-var feature flags, and Task-tool subagent dispatch are all platform-specific. None
  exist in Cowork. *(Consequence: not deployable as-is; the invocation layer must be
  rewritten — done in the transform.)*
- **Domain coverage gap (High, for this user).** The domain evidence profiles ship exactly
  three values (`general_social_science`, `cs_ml`, `humanities_interpretive`). Human
  geography, urban geography, political economy, political ecology, southern urbanism, and
  critical infrastructure studies have **no profile** and fall back to generic social
  science — mis-screening their theory-driven, fieldwork-and-archive evidence base.
  *(Addressed in b/c.)*
- **Heavy dev surface (Medium).** ~95 `test_*.py`, 52 `check_*.py` CI gates, 294 test
  fixtures, 65 eval files, 60 design docs, 12 GitHub workflows — essential to maintaining
  the repo, irrelevant to an end user deploying it. *(Dropped in the transform.)*
- **Onboarding complexity (Medium).** 35+ modes, env flags, and passport mechanics are
  powerful but steep; a Cowork user needs a phrase-based entry path. *(Addressed via
  `COMMANDS.md` and the kernel.)*
- **Fact, not judgment:** the citation-verification clients (Crossref/OpenAlex/Semantic
  Scholar/arXiv) are keyless and run without the plugin — verified live in-sandbox. They
  transfer intact.

---

## (b)+(c) Domain improvements applied

Added `skills/shared/references/geography_domain_profiles.md`: six new evidence profiles
(`human_geography`, `urban_geography`, `political_economy`, `political_ecology`,
`southern_urbanism`, `critical_infrastructure_studies`), each with evidence types,
provenance norms, and critical-gap checklists; extended venue lists (Antipode, EPA, EPD,
IJURR, Geoforum, JPE, Journal of Agrarian Change, etc.); a recognized-frameworks roster
(Harvey, Lefebvre, Smith, Massey, Swyngedouw/Kaika, Roy, Simone, Brenner, Scott, Goldman,
Graham & Marvin, Star, the *Promise of Infrastructure* group); field-idiomatic RQ-framing
patterns; review-criteria adjustments (theoretical contribution as first-class, positional
reflexivity, plural evidence pyramid, no penalty for monograph-heavy bibliographies). The
layer plugs into the existing extension points and stays advisory — it never alters the
A–F grade or blocks ship, matching the base system's contract.

---

## (e) Audit of the transformed skills

**Transform method.** The operating core — 38 agents, 80 references, 21 templates, 52
shared contracts — was preserved **verbatim**; only the four entry-point `SKILL.md` files
were rewritten, by stripping the Claude Code front-matter and prepending a Cowork
adaptation layer (slash→phrase, env-flag→toggle, hook→runnable-tool, routing redirect,
domain-layer hook), then appending the original body unchanged. This maximizes fidelity:
the designed workflow is not paraphrased, only re-fronted.

**Transformed-skills findings.**
- **Invocation correctness (resolved).** All four skills now trigger by natural-language
  description; the 14 slash commands and 3 env flags are mapped in `COMMANDS.md`.
- **Subagent execution (watch).** The 38-agent ensemble was dispatched via Claude Code's
  Task tool. In Cowork it runs as sequential labelled passes, or as Cowork subagents where
  available. *Consequence:* on a single long session this consumes context; mitigation is
  the passport-reset boundary (now a spoken toggle) and running heavy stages on Fable 5,
  light passes on a cheaper model.
- **Integrity gates (preserved, re-homed).** The deterministic checks that were CI hooks
  now run as `tools/` scripts in the code environment. Verified: OpenAlex/Crossref live
  in-sandbox. *Consequence:* the gate is executed on request inside a stage rather than
  fired automatically by git — functionally equivalent, manually sequenced.
- **Cross-references (resolved).** The `.claude/CLAUDE.md` routing note is rebundled as
  `skills/shared/ROUTING.md`; SKILL.md references repointed.
- **Residual risk (Low).** Internal links inside carried-over agent/reference files that
  pointed at dropped dev files (e.g. eval harness) are dead, but those are dev-facing and
  not on any runtime path. Flagged, not load-bearing.
- **No fabrication.** No agent/reference content was invented or summarized away; the
  cycle logic is the author's, intact.

---

## (f) Capability parity against the source

The full designed cycle is preserved. Per stage:

| Stage | Source capability | In transform | Notes |
|---|---|---|---|
| 1 RESEARCH | deep-research, 13 agents, 7 modes | ✅ verbatim | Socratic + systematic review intact |
| 2 WRITE | academic-paper, 12 agents, 10 modes | ✅ verbatim | Style Calibration, Writing Quality Check intact |
| 2.5 INTEGRITY | 7-mode failure checklist + citation/claim audit | ✅ re-homed to `tools/` | runs in code env on request, not git hook |
| 3 REVIEW | reviewer, 5 personas, 0–100 rubrics | ✅ verbatim | EIC + 3 + Devil's Advocate intact |
| 3→4 coaching | up to 8 Socratic rounds | ✅ verbatim | — |
| 4 REVISE | academic-paper revision mode | ✅ verbatim | — |
| 3' RE-REVIEW | verification review | ✅ verbatim | — |
| 3'→4' coaching | up to 5 residual rounds | ✅ verbatim | — |
| 4' RE-REVISE | content-frozen revise | ✅ verbatim | — |
| 4.5 FINAL INTEGRITY | deep Mode-2, zero-tolerance | ✅ re-homed to `tools/` | — |
| 5 FINALIZE | MD / DOCX / LaTeX / PDF | ⚠️ MD/LaTeX native; DOCX/PDF need Pandoc/tectonic | same dependency as source |
| 6 PROCESS SUMMARY | collaboration record | ✅ verbatim | — |
| cross-cutting | Material Passport, cross-model verify, calibration | ✅ preserved as toggles | env flags → phrases |
| domain layer | 3 base profiles | ✅ **+6 geography/PE profiles** (b/c) | net gain over source |

**Parity verdict:** every stage, gate, mode, agent, and checkpoint of the source cycle is
present. Two items are *re-homed* (integrity checks: CI-hook → runnable tool) rather than
lost, and one (DOCX/PDF export) carries the same external dependency as the original.
**Net change vs source:** minus the dev/test/CI infrastructure (not part of the cycle),
plus six domain profiles and a phrase-based entry path.

**Dropped (dev infrastructure only, not cycle capability):** `.github/` workflows,
`tests/` fixtures, `evals/` harness, `scripts/test_*.py`, `scripts/check_*.py` CI gates,
`docs/design/` specs, i18n READMEs. These maintain the source repo; they are not invoked
when a researcher *uses* the skills.
