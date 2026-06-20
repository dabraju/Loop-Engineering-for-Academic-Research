# Style Calibration Protocol

## Purpose

Learns the author's natural writing voice from past writing samples and applies it as a soft guide during paper drafting. The goal is **personalization**, not de-AI-ification — the author's voice should come through in the final text, within the boundaries of discipline conventions.

> **Design boundary**: This is NOT a humanizer. We do not aim to evade AI detectors. We aim to produce text that sounds like the author wrote it, because the author's judgment and style are part of scholarly identity.

---

## When to Use

- **Primary entry point**: `academic-paper/agents/intake_agent` Step 10 (optional)
- **Pipeline carry**: `academic-pipeline` Material Passport carries the Style Profile across all stages
- **Consumers**: `academic-paper/agents/draft_writer_agent`, `deep-research/agents/report_compiler_agent`

---

## Project default (Amaravati): pre-loaded binding profile

In the Amaravati project this protocol does not start from samples. The author's voice has
already been captured, by close reading of the project corpus, in `STYLE-GUIDE.md` at the
project root. Treat that file as the canonical, pre-built Style Profile for every writing
and revision task in this project, and proceed as follows:

- **Skip Step 1 (Sample Collection).** Do not ask the user for writing samples. The profile
  is `STYLE-GUIDE.md`. Set the Paper Configuration Record `style_profile` field to point at
  it so that `draft_writer_agent` and `report_compiler_agent` always treat the profile as
  non-null and apply it (it is never skipped in this project).
- **Skip Step 2 and Step 3 unless re-deriving.** The six dimensions are already expressed,
  in prose, by `STYLE-GUIDE.md` Part B. Read Part B in place of extracting dimensions.
- **Override the priority system below.** `STYLE-GUIDE.md` Part A is binding for this
  project and is NOT soft personal preference. It enters at Priority 1 (HARD): it cannot be
  overridden by generic discipline or journal defaults. Part B enters at Priority 2
  (STRONG). The generic "Priority 3 (SOFT) personal style" tier does not apply here, because
  the profile is the project's mandated standard rather than a learned preference.
- **Conflict resolution.** Where a target venue's house style would violate `STYLE-GUIDE.md`
  Part A (for example a journal that sets em-dashes or mandates the agentless passive),
  follow Part A, log the conflict in Draft Metadata, and flag it to the researcher for a
  decision. Part A is the default; only the researcher may suspend it for a named submission.

The generic, sample-based flow below remains available for any non-Amaravati paper, or if
the researcher explicitly asks to re-derive the profile from fresh samples.

### Dynamic refresh (keep the hybrid voice learning)

`STYLE-GUIDE.md` Part B is a learned voice, not a frozen one. Refresh it so it stays grounded
in the literature and current with the researcher's own hand, while Part A stays fixed.

- **Trigger.** Run a refresh when the Anand and Roy corpus grows, when a new chapter draft is
  approved as canonical, or when the researcher asks to re-learn the voice. Do not refresh
  silently inside a drafting run.
- **Inputs.** The Anand and Roy source corpus that grounds the hybrid voice, plus the latest
  approved chapter prose (the researcher's own writing), weighted toward recent material.
- **Action.** Re-derive the six dimensions over those inputs and update only Part B of
  `STYLE-GUIDE.md` (sentence rhythm, paragraph architecture, the specific-to-structural balance,
  transitions, vocabulary and register, citation habits, the moves the writer avoids). Record
  the refresh date and the inputs at the top of Part B.
- **Invariant.** Never weaken or rewrite Part A through a refresh. The fixed rules override
  generative tendencies and the source style alike; a refresh tunes the learned voice, it does
  not relax the rules. If a refreshed dimension would contradict Part A, Part A wins and the
  contradiction is logged for the researcher.

---

## Calibration Flow

### Step 1: Sample Collection

Ask the user:
> "Do you have past papers or writing samples you'd like me to learn your style from? Providing 3+ samples helps me match your natural voice. This is optional."

**Requirements**:
- Minimum 3 samples recommended (1-2 samples produce unreliable profiles)
- Samples should be the user's own writing (not co-authored sections they didn't write)
- Same language as the target paper preferred
- Same discipline preferred but not required

**Acceptable formats**: PDF, DOCX, Markdown, plain text, pasted excerpts

### Step 2: Dimension Extraction

Analyze each sample across 6 dimensions:

#### Dimension 1: Sentence Length Distribution
- Mean word count per sentence
- Standard deviation (captures variability)
- Rhythm pattern: does the author alternate short-long, or maintain steady length?
- Example profile: `{mean: 22, stddev: 8, rhythm: "variable — mixes 8-word punchy sentences with 35-word complex ones"}`

#### Dimension 2: Paragraph Length Distribution
- Mean sentences per paragraph
- Variation across sections (e.g., shorter paragraphs in Methods, longer in Discussion)
- Example profile: `{mean_sentences: 5, variation: "moderate — 3-7 sentences, shorter in Methods"}`

#### Dimension 3: Vocabulary Preferences
- **Hedging patterns**: which hedging words does the author prefer? ("suggests" vs "indicates" vs "implies")
- **Transition words**: preferred connectives ("However" vs "Nevertheless" vs "Yet")
- **Preferred verbs**: reporting verbs for citations ("found" vs "demonstrated" vs "showed")
- **Formality level**: where on the spectrum from conversational academic to highly formal
- Example profile: `{hedging: ["suggests", "appears to", "may"], transitions: ["However", "In contrast", "Yet"], reporting: ["found", "argued", "noted"], formality: "moderate-formal"}`

#### Dimension 4: Citation Integration Style
- Narrative ratio: how often does the author use "Smith (2024) found..." vs "(Smith, 2024)"
- Citation density: average citations per paragraph
- Citation placement: beginning of paragraph (context-setting) vs end (evidence-backing)
- Example profile: `{narrative_ratio: 0.4, density: 2.3, placement: "mixed — narrative for key claims, parenthetical for supporting"}`

#### Dimension 5: Modifier Style
- Minimal vs elaborate: does the author use many adjectives/adverbs, or keep it lean?
- Abstract vs concrete: preference for abstract concepts or concrete examples?
- Example profile: `{modifier_density: "minimal — lean prose, few adjectives", abstraction: "concrete — prefers specific examples over generalizations"}`

#### Dimension 6: Register Shifts
- How does tone change across paper sections?
- Typically: Methods (neutral/procedural) → Results (descriptive) → Discussion (interpretive/assertive)
- Does the author maintain consistent register or shift noticeably?
- Example profile: `{shifts: "noticeable — cautious in Methods, increasingly assertive in Discussion, most personal voice in Conclusion"}`

### Step 3: Profile Synthesis

Combine the 6 dimensions into a **Style Profile** artifact (see `shared/handoff_schemas.md` Schema 10).

Report to the user:
> "I've analyzed your writing style from [N] samples. Key traits:
> - [1-sentence summary of most distinctive trait]
> - [1-sentence summary of second distinctive trait]
> I'll use this as a soft guide — discipline conventions always take priority."

---

## Consumption Rules — Priority System

When the Style Profile is consumed during writing, apply the following priority hierarchy.
(For the Amaravati project, see "Project default" above: `STYLE-GUIDE.md` Part A is promoted
into Priority 1 as a hard, non-overridable project standard, and Part B sits at Priority 2.)

```
Priority 1 (HARD): Discipline conventions
  → Cannot be violated. E.g., if the discipline requires third-person,
    the author's preference for first-person is overridden.

Priority 2 (STRONG): Target journal conventions
  → If the user has specified a target journal, its style norms take precedence.
    E.g., Nature requires short paragraphs; author's preference for long paragraphs is overridden.

Priority 3 (SOFT): Author's personal style
  → Applied only where it does not conflict with Priority 1 or 2.
    E.g., the author's preferred transition words, hedging patterns,
    citation integration ratio — these are safe to apply.
```

### Conflict Resolution

When personal style conflicts with discipline or journal norms:

1. **Use the norm** (Priority 1 or 2 wins)
2. **Log the conflict** in Draft Metadata:
   ```
   Style conflict: Author prefers passive voice (72% in samples),
   but target discipline (Engineering) conventions favor active voice.
   → Using active voice per discipline convention.
   ```
3. **Notify the user** (once per draft, not per instance):
   > "Note: Your typical use of [trait] differs from [discipline/journal] convention. I've followed the convention, but you can adjust manually if you prefer your style here."

### Safe Dimensions (always applicable)

These dimensions rarely conflict with norms and can be applied freely:
- Preferred transition words (within academic register)
- Hedging word choices
- Reporting verb preferences
- Citation integration ratio (narrative vs parenthetical)
- Modifier density (as long as precision is maintained)
- Sentence length variability patterns

### Risky Dimensions (check before applying)

These dimensions may conflict with discipline/journal norms:
- Voice (active vs passive) — discipline-dependent
- Paragraph length — journal-dependent
- Person (first vs third) — discipline-dependent
- Formality level — journal-dependent

---

## Edge Cases

### Insufficient Samples
If user provides < 3 samples: generate a partial profile with a warning.
> "I have a preliminary style profile from [N] sample(s), but it may not be fully representative. I'll apply it cautiously."

### Mismatched Language
If samples are in a different language than the target paper: extract transferable dimensions only (paragraph structure, citation style, modifier density). Skip vocabulary preferences.

### Co-authored Samples
If user indicates samples are co-authored: ask which sections they wrote. Analyze only those sections.

### Style Evolution
If samples span many years: weight recent samples more heavily (2x weight for samples within 2 years).
