# Runnable integrity & citation tools (Cowork code environment)

These are the deterministic checks that, in Claude Code, ran as CI hooks. In Cowork they
run as ordinary Python in the code environment. Verified reachable in-sandbox: **OpenAlex
and Crossref** (keyless) return live results; arXiv and Semantic Scholar are also keyless
(Semantic Scholar is rate-limited without a key).

| Tool | Purpose |
|---|---|
| `crossref_client.py` | Resolve/verify DOIs and metadata via Crossref |
| `openalex_client.py` | Search/verify works via OpenAlex (keyless, robust) |
| `semantic_scholar_client.py` | Verify works + citation graph via Semantic Scholar |
| `arxiv_client.py` | Resolve arXiv identifiers/metadata |
| `citation_verification_summary.py` | Aggregate per-citation verification verdicts |
| `uncited_assertion_detector.py` | Flag substantive claims lacking a citation |
| `claim_audit_pipeline.py` | L3 claim-faithfulness audit (claim ↔ cited source) |
| `verify_submission_package.py` | Submission-package gate (refs ↔ in-text parity, venue policy) |
| `_text_similarity.py`, `verification_cache.py` | Support utilities |

**Setup once per environment:**
```bash
pip install --break-system-packages -q requests pyyaml
```
Most clients use only the standard library; `requests`/`pyyaml` cover the rest.

**Typical use:** the integrity gates (Stage 2.5 / 4.5) call these to verify every DOI and
flag uncited assertions before the paper advances. You can also run any of them directly,
e.g. "verify these 30 references with the OpenAlex client and report which don't resolve."
