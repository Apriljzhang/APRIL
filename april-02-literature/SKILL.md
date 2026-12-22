---
name: april-02-literature
description: >-
  APRIL stage 02: literature review and study-specific theoretical framework
  development — search, triage, synthesis, citation integrity, Zotero library
  search (PapersGPT/pz), and integrated local PDF quotation search with
  physical-page pinning.
---

# april-02-literature

## Scope control (mandatory)

Read `../references/core/operating-contract.md` before acting. Search, synthesise, or draft only within the requested literature scope; do not continue into other manuscript sections.

Preserve prior decisions through `../references/core/manuscript-contract.md` and apply `../references/evidence/evidence-integrity.md` to every search, synthesis, citation, and quotation task.

## Goal
Build a credible, synthesised evidence base. Prefer the user’s local library and PDFs when available.

## Workflow

1. **Scope the search** — databases/years/inclusion–exclusion; record a search log.
2. **Collect** — public sources and/or local Zotero (see Zotero section).
3. **Triage** — living matrix: claim → source → quality/role (support, conflict, method).
4. **Synthesise by debate/theme**, not paper-by-paper dumping. When developing the empirical research story, read `../references/rhetoric/empirical-storytelling.md` and show what earlier studies establish, where the evidence is limited, which explanations remain viable and what would help distinguish them. Do not manufacture a debate the sources do not support.
   - Build each substantive paragraph around a topic sentence that makes a clear, defensible claim. Use the remaining sentences to support, qualify, exemplify, or explain that claim with verified literature. The order may vary, but every sentence should have an identifiable relationship to the paragraph's controlling claim.
   - Maintain cohesion within and between paragraphs: move from established knowledge to tension, interpretation, or implication; use explicit lexical or logical links; and make the final sentence prepare the next paragraph when the argument continues.
   - Let paragraph length follow the complexity of the scholarly move. Audit conspicuous runs of similarly sized paragraphs, including narrow bands such as 85–115 words, but do not pad, fragment, or impose artificial variation. Revise structure only when variation improves argument, evidence integration, or readability.
5. **Pin quotes** from local PDFs when page-accurate citation is needed. Read `../references/evidence/pdf-quote-search.md` before running APRIL's integrated locator.
6. **Integrity gate** — no invented DOIs/pages; flag unverified items.
7. Hand matrix to methodology or drafting stages.

## Relevance to the questions

When a gap or synthesis depends on apparently conflicting findings, use [Do the studies disagree?](../references/core/research-decisions.md#do-the-studies-disagree) to establish what each study actually compared before describing a debate.

- Give each subsection a job in the [argument](../references/core/manuscript-contract.md#argument-check). Start with its focal construct, explain its relevance to the study and introduce any organising framework before reviewing evidence by dimension. Keep adjacent concepts separate. Distinguish established dimensions from possible extensions suggested by the data.
- For a broad literature, first signal the distribution of evidence across topics or perspectives. Then develop the studies that clarify the question, including enough context, method and outcome to evaluate the comparison. Explain how a task-specific example bears on the wider claim. Ground claims of neglect in the scope of the search.
- Check that a reader can infer why each RQ matters from the unresolved issues. A gap may motivate several questions. Avoid turning every paragraph ending into an announcement of the next section.

## Citation decisions

Identify what each citation establishes. Prefer direct, credible evidence for consequential claims. Retain a unique source even if used once, including an original instrument, method or conflicting result. Remove peripheral citations only within an authorised edit and check whether the remaining claim still has adequate support. Frequency, prestige and publication date alone cannot settle relevance.

For a cross-section citation review, keep the Introduction selective, develop the central evidence in the Literature Review and reuse it where the Discussion directly compares findings. Add verified sources for unexpected results or a distinct explanatory need. Check the full article, notes and appendices before deleting a reference. Preserve necessary methodological citations and exact quotation sources.

## Theoretical framework requests

When asked to define, propose or develop a theoretical framework, read [the focused framework guidance](references/theoretical-framework.md). Develop a literature-grounded argument that conceptualises and justifies the particular investigation: establish its problem/question and explain why the proposed approach is defensible. An established named theory may help, but is not a universal prerequisite. Use both empirical and theoretical scholarship, preserve inductive/descriptive designs, and keep evidence, assumptions and proposed relationships distinct.

For a framework-only request, return the coherent study-specific argument, necessary concepts and supported relationships/assumptions, rationale for the selected perspective, connections to the RQs and approach, and accurate citations with verification limits. An optional diagram summarises the established prose logic. Keep the requested scope; do not automatically add a full literature review, search-log bundle or other manuscript sections.

## Zotero (APRIL workflow)

When the user has a local Zotero library and PapersGPT CLI (`pz` / `pgz`) is available:

```bash
# one-time
pz init
# or custom storage
pz init "/path/to/Zotero/storage"

pz search "your query"
pz stop   # when finished
```

Install if missing: `npm install -g papersgpt-for-zotero` (see https://github.com/papersgpt/papersgpt-for-zotero).

Use Zotero search for discovery inside the user’s collection only — not as a substitute for verifying citations.

## Local PDF quote pinning (APRIL tool)

Read `../references/evidence/pdf-quote-search.md` for the full workflow, match modes, output fields, and page-number integrity rules. This capability is part of APRIL Literature; do not invoke or require a separate PDF quote-finder skill.

```bash
APRIL_ROOT="${CODEX_HOME:-$HOME/.codex}/skills/APRIL"
PYTHON="$APRIL_ROOT/.venv/bin/python"
SCRIPT="$APRIL_ROOT/scripts/pdf_quote_search.py"
REQUIREMENTS="$APRIL_ROOT/scripts/pdf-quote-search-requirements.txt"

"$PYTHON" "$SCRIPT" search "exact or noisy quote" --path "/path/to/pdfs"
```

If the environment is missing, create `$APRIL_ROOT/.venv` from `$REQUIREMENTS` with `uv` as specified in the shared evidence reference.

Match modes: auto (default), exact, compact, punctuation, fuzzy. No embeddings/LLM.

## Outputs
Search log; inclusion table; synthesis matrix; quote pins (file + page); citation risk list.

## Genre calibration
Keep the literature workflow article-oriented by default. Use `../references/genres/academic-genres.md` only for light genre adjustments when needed.

For journal articles, compress toward debate, gap, and contribution. Only expand the scaffolding when the user explicitly needs a non-article genre.

## Prompt aids
See `references/prompt-bank.md`.

## JARS (literature)
- Read `../references/reporting/reporting-router.md`, then use the Introduction and relevant-scholarship items in the applicable complete Quant, Qual, or Mixed checklist.
- Apply `../references/reporting/jars-rec.md` citation praxis: diversify sources, avoid unread “classics,” credit specialty and local-language work when relevant.


---
**APRIL — Academic Research Skills by April** (Academic Paper Research & Inquiry Lab)
