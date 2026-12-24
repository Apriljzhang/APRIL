---
name: april-02-literature
description: >-
  APRIL stage 02: literature review and study-specific theoretical framework
  development — search, triage, synthesis, narrative progression, revision,
  citation integrity, Zotero library search (PapersGPT/pz), and integrated
  local PDF quotation search with physical-page pinning.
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
   - Link each paragraph’s claim to the evidence or unresolved point that precedes it. Apply the [narrative progression check](#narrative-progression) when planning, drafting, reviewing or revising literature review prose.
   - Let paragraph length follow the complexity of the scholarly move. Audit conspicuous runs of similarly sized paragraphs, including narrow bands such as 85–115 words, but do not pad, fragment, or impose artificial variation. Revise structure only when variation improves argument, evidence integration, or readability.
5. **Pin quotes** from local PDFs when page-accurate citation is needed. Read `../references/evidence/pdf-quote-search.md` before running APRIL's integrated locator.
6. **Integrity gate** — no invented DOIs/pages; flag unverified items.
7. Hand matrix to methodology or drafting stages.

## Relevance to the questions

When a gap or synthesis depends on apparently conflicting findings, use [Do the studies disagree?](../references/core/research-decisions.md#do-the-studies-disagree) to establish what each study actually compared before describing a debate.

- Give each subsection a job in the [argument](../references/core/manuscript-contract.md#argument-check). Start with its focal construct, explain its relevance to the study and introduce any organising framework before reviewing evidence by dimension. Keep adjacent concepts separate. Distinguish established dimensions from possible extensions suggested by the data.
- For a broad literature, first signal the distribution of evidence across topics or perspectives. Then develop the studies that clarify the question, including enough context, method and outcome to evaluate the comparison. Explain how a task-specific example bears on the wider claim. Ground claims of neglect in the scope of the search.

## Narrative progression

**Required for literature review prose.** Make the reasoning explicit and let the structure remain implicit. Readers should arrive at the next issue through the argument itself, without being told what the next subsection will discuss.

1. **Plan around one central problem.** In working notes, identify what each subsection establishes, what remains unresolved and why that matters for the study. Let the unresolved issue motivate the next subsection. Where several strands run in parallel, show how each bears on the same problem and where they converge.
2. **Embed the research gap in each substantive subsection.** Place the unresolved issue beside the evidence that exposes it. Specify what the cited studies can establish, what their comparison or evidence leaves open and why the distinction matters. A subsection may sharpen a shared gap. Avoid inventing a separate deficit for every topic, repeating “little is known” or saving all the gaps for the end.
3. **Read across the boundary.** Read the closing sentences of one subsection alongside the opening of the next. Carry forward a specific distinction, consequence or example that needs further explanation. Preserve effective topic sentences and the author’s wording. If the connection is missing, revise the reasoning or order before adding transitional phrases. Avoid routine previews and formulaic closing sentences.
4. **Read again with the headings hidden.** Can a reader explain why this issue arises here and what the next paragraph adds? If only a heading or a repeated keyword connects the passages, repair the weakest link and reread them. In a review-only task, identify the break and explain the missing inference.
5. **Briefly synthesise the gaps immediately before the research questions.** In a few sentences, draw the unresolved issues into a single rationale for the study. Introduce no new gap here. A reader should be able to anticipate the substance of each question. Trace each question back to the evidence in the relevant subsections and check that each gap contributes to the study’s purpose. Several gaps may converge on one question, and one gap may motivate several questions.

*Hypothetical example.* Two writers make identical revisions. One accepts a suggestion on trust. The other weighs it against the evidence in the draft. The revision record alone cannot tell us how either writer reached that decision. Their reasons for accepting the suggestion may reveal how they evaluated the advice.

The limits of revision records motivate the shift from feedback uptake to evaluative judgement. Use the study’s own evidence to develop an equally specific connection.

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
