# Loop-Engineering Doctrine (acadres)

*Added 2026-06-20. This is the operating doctrine for how acadres runs as a loop: when to
loop, what the loop is made of, how to keep it honest, and how to run it on a budget. It
harmonizes two sources, mapped onto the machinery acadres already has.*

**Sources.** (1) @0xCodez, "Loop engineering: the 14-step roadmap from prompter to loop
designer" (the structural logic). (2) @alex_prompter, "five plays I run instead of a loop"
(the cost discipline). Both are practitioner posts, not peer-reviewed; the dramatic cost
figures in them (the "8x code merged," the "$1.3M / $300k month," the per-day dollar
breakdowns) are illustrative and partly self-caveated at the source. Use the *mechanisms*,
not the numbers. (3) The concrete instruments in Section G are adapted from the ARS-LE fork
`dabraju/Loop-Engineering-for-Academic-Research` (CC-BY-NC, itself a fork of ARS by Cheng-I
Wu); the AI-research failure-mode taxonomy traces to Lu et al. (2026), *Nature* 651, 914–919.

**Precedence.** This doctrine governs *how* the pipeline is operated, not *what* is true or
canonical. `protocol/` (especially `01-facts-and-canon.md`) and the `amaravati-*` skills win
on any overlap. `amaravati-pipeline` is the loop orchestrator; acadres is the component
library beneath it. Cross-model verification stays OFF unless the researcher enables it.

---

## A. When to loop — the gate (run this before automating anything)

A loop amortizes setup cost across many runs and replaces *you* as the prompter. It only
pays off under four conditions. Miss one and a single well-aimed prompt is cheaper and
better.

1. **The task repeats** (at least weekly), so setup cost amortizes. A one-off is a script
   you run once, not a loop.
2. **Verification is automated** — something can fail the work without you in the room (a
   test, type check, linter, build, or here a citation/claim/style gate). No automated gate
   means you are back in the chair reading every diff, which is the job the loop was meant to
   remove.
3. **The token budget can absorb the waste.** Loops re-read context, retry, and explore;
   that burns tokens whether or not a run ships. On a metered plan this is the binding
   constraint (see Section D).
4. **The agent has senior-engineer tools** — logs, a reproduction environment, the ability
   to run what it produces and see what breaks. Without them the loop iterates blind.

**What this means for an academic dissertation.** Most of the substantive work fails the
test on purpose. Chapter drafting, analysis, framing, and "is this argument any good" are
**judgment calls** where "done" is a scholarly decision, not a passing test. Per both posts
*and* `protocol/`, these stay human-steered, one section at a time. Keep the loop off them.

The work in this project that genuinely *passes* the gate is narrow and machine-checkable,
and acadres already gates it:

- citation verification and hallucination detection (Crossref / OpenAlex / Semantic Scholar
  triangulation in `tools/`),
- claim-to-reference alignment audit (`ARS_CLAIM_AUDIT`),
- style/prose linting (no em-dashes, comma splices, banned terms per `STYLE-GUIDE.md`),
- reference reconciliation (every in-text cite present in the bibliography; no orphans),
- the two integrity gates (2.5 pre-review, 4.5 final) run by `_SHARED/run_integrity_gate.py`.

**The 30-second checklist for a specific task** (miss one box, keep it a manual prompt):
repeats at least weekly · an objective gate can reject bad output · the agent can run/verify
what it changes · there is a hard stop (token/iteration/time cap) · a human reviews before
anything irreversible (a merge, a submission, a deletion).

**When a loop *is* worth paying for:** bounded run, the finish line is an objective gate, and
an hour of your time is worth more than the tokens. In this project that is the integrity and
citation sweep over a finished draft, not the writing of it.

---

## B. The five building blocks — and where acadres already has them

Loop engineering is five primitives. acadres implements all five; the doctrine's job is to
name them so they are used deliberately, not reinvented.

| Block (post 1) | What it is | Where it already lives in this project |
|---|---|---|
| **Automations** (the heartbeat) | a run that fires on a cadence/event and stops on a condition | `amaravati-pipeline` stages; Cowork scheduled tasks; the staged 10-step cycle |
| **Worktrees** (parallel without chaos) | isolated checkouts so parallel agents do not collide | git worktrees; subagent `isolation: worktree` for fan-out reads |
| **Skills** (write project knowledge once) | `SKILL.md` read every run so context is not re-derived | the `amaravati-*` skills, acadres skills, `protocol/`, `STYLE-GUIDE.md` |
| **Connectors** (touch real tools, via MCP) | read trackers/DBs/APIs, not just files | the citation APIs in `tools/`; any MCP connectors enabled |
| **Sub-agents** (keep the maker away from the checker) | one model generates, a *different* one critiques | the integrity gate + the reviewer panel (EIC + reviewers + Devil's Advocate); Tier-A judgment vs cheap mechanical passes per the model policy |

The maker/checker split is the single most important one and is non-negotiable in a loop:
the agent that wrote the prose is "too nice grading its own homework." The integrity gate and
the review panel are exactly that independent checker, and the cross-index citation check is a
checker that cannot be talked into agreeing.

---

## C. Build it right — the guardrails (the failure modes that make loops fail quietly)

1. **The state file.** "The agent forgets; the file does not." Persistent state outside any
   one conversation records what is done and what is next, so a run resumes instead of
   restarting. In this project that is `STATE.md` (session trajectory), the per-chapter
   passport / evidence ledgers, and the registers. A standing high-level spec the agent
   rereads each run (`protocol/01`, the RQ register, `STYLE-GUIDE.md`) is the companion: state
   says where you are, the spec says where to go.

2. **The minimum viable loop.** If a task passes the gate, build the smallest thing that
   works: one automation, one skill, one state file, one objective gate. Get one manual run
   reliable first, turn it into a skill, then wrap it, then schedule it. Skipping ahead is how
   loops fail in production.

3. **The Ralph-Wiggum failure** (the loop exits on a half-done job, or never exits). Caused by
   no real verifier, soft completion conditions, or no hard stop. The fix is an *objective*
   gate (a check that returns pass/fail), not a second optimist agent with an opinion — which
   is precisely what the integrity gate provides. Related measured failure modes: **goal
   drift** over long sessions (mitigate by rereading the standing spec each run),
   **self-preferential bias** (mitigate with the independent checker), **agentic laziness**
   (mitigate with an objective stop condition checked by a fresh pass).

4. **Comprehension debt.** The faster a loop ships text you did not write, the larger the gap
   between what the document contains and what you understand. For a dissertation this is the
   real bill, not tokens: the day you must defend, at a committee table, an argument or a
   citation no one on the team actually read. Mitigation: read the diffs; spot-check that the
   gate still catches what it claims to (gates rot — recall the upstream's own audit found a
   31% citation error rate surviving three integrity rounds); keep the loop off
   judgment-call work.

5. **The security tax.** An unattended loop is an unattended attack surface. Skills and
   corpus files are injection vectors — audit sources before trusting them; the reviewer
   skill's "untrusted review materials" IRON RULE encodes this. Keep verbose logging off in
   long runs (credentials leak into logs), and re-audit any tool permission scope periodically.

---

## D. Cost discipline — the five budget plays (run these *instead of* an expensive loop)

The premise of the second post: a loop trades your time for the model's tokens, which is a
free trade only for someone who is not paying. On a budget, you get most of what a loop gets
for a fraction of the bill by out-thinking it. These five plays are the default operating mode
for this project.

1. **Spend the thinking before the tokens.** Most of a loop's cost is recovery from a vague
   start. Here that means: confirm the verbatim RQ before drafting; write the section spec
   (function, evidence, target length, definition of done) before generating prose. One
   well-specified pass reaches what thirty looping turns would circle. This is already
   mandated by `protocol/` (confirm RQ, one section at a time, researcher supplies draft
   content before Observations/Analysis).

2. **Plan cheap, execute expensive.** Do not route reading, summarizing, lookups, and
   mechanical normalization to the Tier-A judgment model. Use a cheap model for corpus reads,
   citation formatting, and lint passes; reserve the strong model for the genuinely hard parts
   (argument, analysis, voice, review judgment). This is the project model policy
   (`_SHARED/model_policy.md`); the doctrine just says to honor it ruthlessly.

3. **Turn on prompt caching.** A loop re-sends the same stable context every turn; caching is
   the thing that discounts exactly that. Mark the stable surface — the kernel/INSTRUCTIONS,
   `protocol/01` standing facts, `STYLE-GUIDE.md`, large reference docs — as cacheable so every
   call after the first reads it cheaply. For any job that does not need an answer this second,
   batch it. (This is why the 2026-06 effort to keep the always-on instruction surface *small*
   matters: a lean, stable kernel is the cheapest thing to cache and re-read.)

4. **Engineer the context; do not iterate into it.** "Delegate reads, centralize writes."
   Send bulky reading — corpus search, reading forty transcripts to find one quote, scanning
   the literature matrix — to a cheap side-agent (a subagent) that returns a short summary. The
   main thread reads the summary, not the forty files, and never carries the whole corpus in
   its window. This project already works this way (the audit and corpus scans in this very
   effort were delegated to subagents); the doctrine makes it the rule.

5. **Be the loop yourself, with a hard cap if you automate.** The cheapest loop runs in your
   head: the agent does one step, you read and correct it, you point it at the next. Three
   passes you steered beat thirty the agent ran alone, and you know where each one went. If you
   *do* automate a qualifying narrow task, cap it — a fixed iteration count, a token ceiling, a
   time box. A loop with no cap is an open tab. (The maker/checker gate decides quality; the cap
   decides spend.)

---

## E. The one metric, and the default stance

**Metric.** Judge a loop by **cost per accepted change**, not tokens spent, tasks attempted, or
runs scheduled. If the accepted-change rate is low, the loop is generating review work it was
supposed to remove, and it is losing. For this project the analogue is: cost per
*verified, committee-defensible* paragraph or citation, not words generated.

**Default stance.** Loops are powerful and, for most work here, more expensive than they look.
The honest version: this dissertation does not need an autonomous loop. It needs (i) the
narrow, objective gates acadres already runs on finished drafts, and (ii) the five cost plays
applied to everyday work. Spend the thinking before the tokens, send cheap work to cheap
models, cache what repeats, keep the context lean, and stay in the loop yourself.

---

## F. Quick reference — the loop made of acadres parts

```
spec first (confirm RQ + section spec)         ← Play 1 / Block "skills"
   │
   ▼
cheap side-agent gathers corpus → short summary ← Play 4 (delegate reads)
   │
   ▼
Tier-A model drafts ONE section (human-steered) ← Play 2/5, protocol one-section rule
   │
   ▼
independent checker: integrity gate + citation   ← Block "sub-agents" (maker≠checker)
triangulation + style lint  (objective pass/fail) ← guardrail C3 (no Ralph-Wiggum)
   │
   ▼
human reviews the diff, updates STATE/registers   ← guardrail C1/C4, hard checkpoint
   │
   ▼
repeat for next section  (hard cap if automated)  ← Play 5 cap
```

Stop conditions are objective (gate passes) and human-gated (you approve before anything
irreversible). Context stays lean and cached between steps. That is the doctrine in outline;
the concrete instruments follow.

---

## G. Concrete instruments (adapted from ARS-LE, CC-BY-NC; see Sources)

These operationalize Sections A–D and are tuned to this project. Reusable templates live in
`skills/shared/loop_templates/` (acadres-relative; `skills/acadres/skills/shared/loop_templates/`
from the project root).

### G1. Condition 0 — size the bill before you build (Section A)
Estimate cost before automating: `est_cost ≈ context_tokens × turns × price_per_token ×
(1 − cache_fraction)`. Illustration (figures illustrative; verify against current pricing): a
30,000-token context over 40 turns at ~$3/M input with 80% cached ≈ $0.72 per item; 25 items
≈ $18; 100 ≈ $72. If the estimate is not comfortably below the value of the time it saves, do
not loop.

### G2. What to cache, what not to (Play 3, made concrete)
**Cache** (stable, re-read every run): the kernel/INSTRUCTIONS, `protocol/01` standing facts,
`STYLE-GUIDE.md`, the RQ register, any coding scheme, the positionality statement, large
reference docs. **Do not cache** (changes every run): the live `STATE.md`/passport, the current
transcript or section under work, the prior run's results.

### G3. Tiered model routing (Play 2, made concrete; cross-check `_SHARED/model_policy.md`)
**Cheap model:** corpus/file scans, citation formatting, reference normalization, mechanical
counts. **Tier-A judgment model:** argument and analysis, coding boundary/negative cases, voice
revision, review judgment, positionality critique. Never route the easy 90% to the Tier-A model.

### G4. Two cost monitors for the guardrails (Section C)
- **Context-growth check:** is the stable context actually cached, or is the window growing
  each run? A growing window means paying to re-process the same context.
- **Model-tier-misrouting check:** is a Tier-A model doing deterministic work a cheap model
  should do? These two checks are the difference between an affordable loop and a runaway bill.

### G5. Corpus-scan + anonymization HOLD pattern (Play 4 + security tax)
For the 131-interview corpus, a read step should hash files (SHA-256) to process only new or
changed ones, never re-read unchanged transcripts, skip the makers entirely when nothing
changed, and **HOLD** any file whose anonymization is unverified (participant names in
filenames; not in the anonymization register) until you confirm. The HOLD is not overridable by
automation. This serves the budget (no wasted re-reads) and the security tax (no identifiers
into logs) at once.

### G6. Reusable templates (`loop_templates/`)
- `LOOP_STATE_template.md` — the state file: last run, in-progress, completed, **escalations
  (append-only; never closed without your written judgment)**, lessons, stop-condition tracking,
  **token-budget cap (required)**, and the local-data registry.
- `VISION_template.md` — the standing spec re-read each run: RQ, framework, epistemology,
  bounded analytical goal, in/out-of-scope, quality criteria. State says where you are; vision
  says where to go.
- `positionality_template.md` — social location (incl. caste, language), relationship to site,
  epistemological commitments, power relations and mitigations, known blind spots. Useful for
  the ethnographic fieldwork independent of any loop.

### G7. Citable backbone for the failure modes (Section C)
The AI-research failure taxonomy (frame-lock, hallucinated citation/result, methodology
fabrication, and so on) traces to Lu et al. (2026), *Nature* 651, 914–919. Frame-lock (locking
an early framing) and methodology fabrication are the two modes most relevant to dissertation
work; the integrity gates at 2.5/4.5 already screen for them.
