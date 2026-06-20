# Deploy the Academic Research Skills in Cowork — step by step (item h)

Two methods. **Method A (project folder)** matches the kernel + progressive-disclosure
pattern and needs no settings changes — recommended. **Method B** registers them as
formal cross-project Skills.

---

## Method A — project folder (recommended)

### Step 1 — Put the package in a project folder
Create (or reuse) a Cowork project folder and copy the package into it:
```bash
mkdir -p ~/Documents/Research
cp -R /path/to/acadres-cowork/* ~/Documents/Research/
```
Result:
```
Research/
├── INSTRUCTIONS-KERNEL.md
├── skills/  (deep-research, academic-paper, academic-paper-reviewer,
│             academic-pipeline, shared/, COMMANDS.md)
└── tools/   (citation/integrity scripts + README)
```

### Step 2 — Create the Cowork project
Claude Desktop → **Projects → + → Use an existing folder** → select `Research/` → name →
**Create**. Confirm the folder shows under **Context**.

### Step 3 — Load the kernel into Instructions
Open `INSTRUCTIONS-KERNEL.md`, copy its full contents, paste into the project
**Instructions** field. Paste **only the kernel** — the skills stay as files and are read
on demand. (This is the drift-resistant pattern: small always-on surface, detail fetched
per task.)

### Step 4 — One-time tool setup
In a task, say: "Install the citation tools" — or run:
```bash
pip install --break-system-packages -q requests pyyaml
```
Verify: "Use the OpenAlex client to look up 'accumulation by dispossession'." (Confirmed
working in the Cowork sandbox.)

### Step 5 — Run the pipeline
Natural language triggers everything (see `skills/COMMANDS.md`):
- Full run: **"Run the full academic pipeline on [your topic]."**
- Single stage: **"Do a systematic literature review on [topic]."** /
  **"Review this manuscript."** / **"Help me revise — I have reviewer comments."**
- Guided: **"Guide me through my paper structure."** (Socratic plan mode)
- Toggle: **"Enable the claim-faithfulness audit."** (was `ARS_CLAIM_AUDIT=1`)

For your work, add the domain cue once per task: **"This is an urban political ecology
paper — use the urban_geography + political_ecology profiles."**

### Step 6 — Run on the right model
Heavy stages (research synthesis, peer review, integrity audit) on **Fable 5**;
mechanical passes (formatting, citation normalization) can drop to **Haiku**. For long
multi-session runs, say **"use passport reset boundaries"** to checkpoint cleanly.

---

## Method B — formal cross-project Skills
If you want these in every project, not just one folder:
1. Zip each skill folder under `skills/` so each contains its `SKILL.md` (+ its
   agents/references/templates).
2. Claude → **Settings → Capabilities → Skills → Upload**; upload each skill.
3. Keep `tools/` in whatever project needs runnable citation checks (uploaded skills run
   their *instructions*; the Python tools still execute in a project's code environment).
4. Method B decouples them from this folder's domain layer — to keep the geography
   profiles available everywhere, include `geography_domain_profiles.md` inside the
   `academic-paper` and `academic-paper-reviewer` skill folders before zipping.

---

## What runs where — expectations
- **Runs in Cowork as designed:** all four skills, the agent passes, the integrity/citation
  tools (OpenAlex/Crossref verified live), Markdown and LaTeX output.
- **Needs an external dependency (same as the source):** DOCX export needs Pandoc; PDF
  needs tectonic + fonts. Ask and the pipeline will produce Markdown/LaTeX if those aren't
  present.
- **Sequencing note:** the 38-agent ensemble runs as sequential passes in one session
  rather than parallel Task-tool subagents. It works; it just means a full pipeline is a
  longer session — use the passport-reset toggle and step models up/down to manage it.
- **Not included:** the dev/test/CI infrastructure (not needed to use the skills) — see
  AUDIT-AND-PARITY.md.

## Licence reminder
CC-BY-NC-4.0 (non-commercial; keep attribution to the original author).
