# Geography & Political-Economy Domain Profiles

> **Extension layer (added in the Cowork transform).** This file extends the ship-ready
> enum in `academic-paper/references/domain_evidence_profiles.md` and the venue lists in
> `academic-paper-reviewer/references/top_journals_by_field.md` and
> `deep-research/references/source_quality_hierarchy.md`. Like the base profiles it is
> **advisory only**: it changes which evidence types screening *admits*, which venues and
> theorists the agents recognize, and which review criteria apply — it never changes the
> A–F Overall Grade and never blocks ship.
>
> **Why this exists.** The base system has `general_social_science`, `cs_ml`, and
> `humanities_interpretive`. Human geography and its cognate critical fields fit none of
> these cleanly: they are theory-driven and interpretive like the humanities, empirical
> and fieldwork-based like social science, and they treat *space, scale, and materiality*
> as analytical objects in ways neither base profile captures. Without this layer, a
> human-geography manuscript falls back to `general_social_science` and is screened and
> reviewed against norms that misread its theoretical apparatus and its evidence base.

---

## New domain evidence profiles

Six profiles, each usable as a `domain_evidence_profile` value at intake. They share a
common spine (critical-theoretical social science with spatial/relational analysis) and
differ in evidence emphasis.

| Profile | Standard evidence types | Provenance norms | Critical gaps to surface |
|---|---|---|---|
| `human_geography` | Peer-reviewed empirical + theoretical articles; ethnography; qualitative fieldwork; archival and documentary sources; critical secondary literature; monographs | Journal/monograph; fieldwork and archival provenance carry equal weight to quantitative sources; recency is not a quality signal for theory | Theory deployed decoratively rather than analytically; thin empirical grounding behind structural claims; scale or positionality unexamined |
| `urban_geography` | Case studies; comparative urban analysis; planning and statutory documents; municipal/parastatal data; ethnography; spatial data and maps | Mix of scholarly and grey/governmental sources; document provenance must be explicit (issuing body, date, status) | Single-city generalization presented as theory; planning documents read as fact rather than as state speech-acts; absent comparative or relational framing |
| `political_economy` | Peer-reviewed theoretical + empirical work; political-economic data series; state and institutional records; archival material; canonical texts (Marx, Polanyi, Harvey, etc.) | Journal/monograph; institutional and statistical provenance; canonical older texts are normative, not stale | Mechanism unspecified (what concretely links capital and outcome?); "the state"/"capital" treated as unified agents; quantitative claims without a series behind them |
| `political_ecology` | Empirical fieldwork; mixed social–environmental evidence; ethnography; environmental/land/hydrological data; archival and policy material; critical secondary literature | Fieldwork and environmental-data provenance; combine social and biophysical evidence; recency matters for environmental data, not for theory | Social claims with no environmental evidence (or vice versa); apolitical "degradation narratives"; access/vulnerability asserted without grounding |
| `southern_urbanism` | Case studies and ethnography from the global South; comparative and relational analysis; theory-from-the-South; vernacular/grey sources; postcolonial archival material | Southern and vernacular sources carry full weight; provenance must resist northern-default generalization | Importing northern urban theory unreflexively; treating the Southern city as deviation/lack; extraction of cases without conceptual contribution |
| `critical_infrastructure_studies` | STS and infrastructure ethnography; sociotechnical case studies; engineering/technical documents read critically; maintenance and breakdown accounts; network and flow data | Combine technical-document and ethnographic provenance; technical specs read as social objects, not ground truth | Technological determinism; infrastructure as backdrop rather than analytic; ignoring labour, maintenance, and breakdown |

**Selecting a profile** records it on the Material Passport `Domain Evidence Profile` row
and is consumed by `academic-paper`'s `literature_strategist_agent` and the reviewer's
field analyst. When a manuscript spans several (common — e.g. an urban-political-ecology
land study is `urban_geography` + `political_ecology` + `political_economy`), record the
primary and note the secondaries; screening admits the union of their evidence types.

---

## Venues (extends `top_journals_by_field.md`)

Recognized as field-appropriate targets and as expected citation venues during review.

**Human / urban geography & urban studies:** *Antipode*; *Environment and Planning A:
Economy and Space*; *Environment and Planning D: Society and Space*; *Progress in Human
Geography*; *Transactions of the Institute of British Geographers*; *Geoforum*;
*International Journal of Urban and Regional Research (IJURR)*; *Urban Studies*; *Urban
Geography*; *Annals of the American Association of Geographers*; *Society and Space*;
*City*; *Environment and Urbanization*; *Regional Studies*; *Dialogues in Human
Geography*.

**Political economy:** *Review of International Political Economy*; *New Political
Economy*; *Economy and Society*; *Capital & Class*; *Journal of Agrarian Change*;
*Journal of Peasant Studies*; *Competition & Change*; *Antipode* (overlap); *Environment
and Planning A* (overlap).

**Political ecology:** *Journal of Political Ecology*; *Geoforum* (overlap); *Antipode*
(overlap); *Environment and Planning E: Nature and Space*; *World Development*; *Annals
of the AAG* (nature–society); *Capitalism Nature Socialism*; *Ecology and Society*;
*Political Geography*.

**Southern urbanism:** *IJURR* (overlap); *Urban Geography* (overlap); *Environment and
Urbanization*; *City*; *Planning Theory*; *Urban Studies* (overlap); *Antipode*
(overlap); *South Asia / area-studies urban journals* as appropriate.

**Critical infrastructure studies:** *Environment and Planning D* (overlap); *Society and
Space*; *IJURR* (overlap); *Science, Technology, & Human Values*; *Social Studies of
Science*; *Mobilities*; *Big Data & Society*; *Environment and Planning F*.

> Treat this list as recognition, not a hierarchy. A correct citation to a field-defining
> monograph (e.g. a university-press book) is fully valid; do not down-rank book sources
> in these fields — monographs are primary venues here, unlike in `cs_ml`.

---

## Theoretical frameworks the agents should recognize

Recognizing these prevents the reviewer from flagging field-standard apparatus as
"unsupported jargon," and lets the writer deploy them precisely rather than decoratively.

- **Production of space / uneven development:** Lefebvre; Harvey (*Limits to Capital*,
  secondary circuit of capital, spatial fix); Neil Smith (uneven development, production
  of nature, rent gap); Massey (relational space, power-geometry).
- **Accumulation, dispossession, land:** Harvey (accumulation by dispossession); Marx and
  Luxemburg (primitive accumulation); Polanyi (fictitious commodities, double movement);
  Levien (regime of dispossession, land-broker state); Li (what is land; capitalist
  relations); Bernstein (agrarian question).
- **Urban political ecology:** Swyngedouw and Kaika (socio-natural metabolism,
  urbanization of nature); Heynen/Kaika/Swyngedouw (*In the Nature of Cities*); Gandy
  (metabolic city); Robbins, Watts, Blaikie (political ecology of access and
  vulnerability); Jason Moore (world-ecology, cheap nature).
- **State, scale, rescaling:** Brenner (state rescaling, planetary urbanization); Jessop
  (regulation, strategic-relational state); Scott (legibility, high modernism).
- **Southern / postcolonial urbanism:** Roy (urban informality, worlding, dispossessive
  collectivism); Simone (people as infrastructure); Robinson (ordinary cities,
  comparative urbanism); Bhan, Ghertner, Benjamin (South Asian urban politics);
  Chatterjee (political society).
- **Speculative / financialized urbanism:** Goldman (speculative urbanism, parastatal
  world-city making); Searle (real estate and the neoliberal imagination); Halbert,
  Weber (financialization of the built environment).
- **Critical infrastructure / STS:** Graham and Marvin (splintering urbanism); Star
  (infrastructure as relational, invisible until breakdown); Larkin (poetics and politics
  of infrastructure); Anand, Appel, Gupta (*The Promise of Infrastructure*; hydraulic
  citizenship); Bowker and Star (sorting things out).

---

## Research-question framing patterns (extends `rq_framing_patterns`)

Field-idiomatic RQ shapes the deep-research RQ agent and the reviewer should treat as
well-formed (not as "unfalsifiable" or "vague"):

- *How is X produced/enacted/assembled, and with what consequences for whom?* (processual,
  constitutive — standard in critical geography; not a defect for lacking a hypothesis)
- *Through what mechanisms does process X redistribute Y across space/scale?* (demands an
  explicit mechanism — the reviewer should require it)
- *How does the case of X extend, complicate, or challenge framework F?* (the contribution
  is conceptual; the case must do theoretical work, not merely illustrate)
- *Whose nature/space/infrastructure is produced, at what cost, through what relations?*
  (UPE/critical-infrastructure idiom)

**Review note:** in these fields, "the research question is not a testable hypothesis" is
**not** a valid criticism by itself — interpretive and constitutive questions are
field-standard. The valid criticisms are: the mechanism is unspecified; the case does no
conceptual work; the theoretical claim outruns the evidence; positionality or scale is
unexamined.

---

## Review-criteria adjustments (extends reviewer `quality_rubrics` / `review_criteria_framework`)

When the manuscript's profile is one of the six above, the reviewer agents adjust emphasis
(weights stay within the existing rubric; this re-reads them, it does not rescore the A–F):

- **Theoretical contribution** is a first-class evaluation axis, not a preamble — does the
  case extend/complicate/challenge a framework, and is that argued or merely asserted?
- **Claim–evidence proportionality** is read in field terms: a structural claim ("the
  state engineered dispossession") needs documentary or ethnographic grounding, not a
  regression; an environmental claim needs environmental evidence.
- **Positionality and reflexivity** are legitimate review criteria here; their absence is
  a real (not stylistic) gap for fieldwork-based work.
- **Relational / comparative framing** — single-case work should say what it is a case
  *of*; the reviewer may require the relational move without demanding multi-site data.
- **Do not penalize**: monograph-heavy bibliographies; theory-forward introductions;
  qualitative-only evidence where the question is interpretive; non-northern empirical
  focus.

---

## Source-quality reading (extends `source_quality_hierarchy.md`)

For these profiles the evidence "pyramid" is **plural**, not a single ladder with RCTs on
top. Field-defining monographs, peer-reviewed theoretical articles, ethnography, and
primary/archival/statutory documents are all high-value when their provenance is explicit.
Grey and governmental sources (planning documents, parastatal data, NGO reports) are
admissible and often essential — but must be read critically, with issuing body, date, and
status named, and treated as situated speech-acts rather than neutral fact. Recency is a
quality signal for environmental and statistical data, not for theory.
