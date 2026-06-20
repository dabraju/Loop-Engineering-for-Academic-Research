# Command translation — Claude Code slash commands → Cowork phrases

Cowork has no slash commands. The 14 original `ars-*` commands map to natural language.
Say the phrase; the matching skill triggers by description.

| Claude Code command | Say in Cowork |
|---|---|
| `/ars-full` | "Run the full academic pipeline on [topic]." |
| `/ars-plan` | "Plan my paper" / "Guide me through my paper structure." |
| `/ars-outline` | "Outline a paper on [topic]." |
| `/ars-lit-review "<topic>"` | "Do a literature review on [topic]." |
| `/ars-reviewer` | "Review this paper" / "Peer-review this manuscript." |
| `/ars-revision` | "Help me revise" / "I have reviewer comments." |
| `/ars-revision-coach` | "Coach me through the revision." |
| `/ars-abstract` | "Write the abstract." |
| `/ars-citation-check` | "Check the citations in this draft." |
| `/ars-format-convert` | "Convert this to LaTeX / DOCX / APA-7." |
| `/ars-disclosure` | "Generate the AI-use disclosure." |
| `/ars-mark-read` / `/ars-unmark-read` | "Mark these sources as read / unread." |
| `/ars-cache-invalidate` | "Invalidate the verification cache for [source]." |

**Feature toggles** (were environment variables):
| Flag | Say |
|---|---|
| `ARS_CLAIM_AUDIT=1` | "Enable the claim-faithfulness audit." |
| `ARS_PASSPORT_RESET=1` | "Use passport reset boundaries (for long multi-session runs)." |
| `ARS_CROSS_MODEL=1` | "Run cross-model verification on the devil's-advocate critique." |

Toggles default OFF; turn one on only when you ask for it.
