# Epistemic network analysis (ENA)

## When to use it

Use ENA when a question concerns **which coded ideas or practices occur in connection with one another** within a theoretically meaningful context. Explain the connection in everyday language. For example, when participants describe a practice, which forms of reasoning do they mention in the same passage?

Use [content analysis](qualitative-coding-analysis.md) for what was described and by how many people. Use the appropriate thematic approach for patterned meanings. [Psychological networks](network-analysis.md) address different relationships, such as conditional associations among measured variables. A request for a more advanced method alone provides no reason to fit ENA.

## Define the observations before counting

1. **Unit whose network is estimated.** Identify the person, team or other entity, any repeated observations and the independent unit for comparison. Specify which rows contribute to whose network, particularly with several speakers. Never match records across sources on an assumed identity.
2. **Coded row and conversation.** Define the segment of text or interaction, the ordering key and the boundaries that stop connections. Retain private source locators. Document how prompts, interviewer content, repeated descriptions, translations and missing codes are handled. An uncoded passage and a missing passage have different implications.
3. **Stanza or window.** Explain why codes in that span can meaningfully be linked. Specify fixed passages, whole conversations or moving windows, including the focal row, direction, width and boundary resets. State which pairs count and how overlapping windows treat repetitions. Do not link adjacent interviews or unrelated responses. Check one window by hand against the implementation.
4. **Code structure.** Define the nodes, permissible overlaps and subcode-to-parent mapping. Where content analysis supplies practice codes, reuse that mapping and reconcile any differences. For binary parent presence, several child codes still activate the parent once in the defined span. Avoid interpreting a child and its automatically inferred parent as independent evidence of a connection. Record revisions and regenerate affected results after changes.

## Compute and verify

- Check the passage-to-code mapping against the source and any qualitative summary. If a described practice is missing from the coding, check the original passage, segmentation and code definition. Keep affected comparisons provisional and outside final Findings until reconciled. Never add a code just to make the results agree.
- Specify binary or weighted accumulation, directed or undirected edges, included pairs and exclusions. For undirected pairs of distinct codes there are `k(k−1)/2` possible edges before masking. Preserve the order of the edge vector. Sum the declared contributions for each unit and retain raw counts, eligible units, segment counts and evidence for important pairs.
- State the normalisation and the space over which it is computed. With spherical normalisation, divide each nonzero unit vector by its Euclidean length. Count and report zero-length networks and justify their handling. A unit without an eligible pair cannot be normalised by division. Document decisions about sparse units, weighting and any exclusions.
- Distinguish filtering the displayed edges from changing the network before normalisation. For an equal-unit mean, average the individually normalised vectors. Pooling raw counts first gives more influence to units with more connections. Record the aggregation and denominators for each group or source.
- Describe the analysis actually run. A summary of normalised co-occurrences supports claims about those weights. If reporting an ENA projection, record centring, dimensional reduction, rotation, retained dimensions, fit diagnostics, coordinate interpretation and common scales across groups. Verify projected patterns against the weights and excerpts. Do not infer separation, trajectories or significance from a selected pair or from visual distance alone.
- For group inference, check comparability of prompts, coding opportunities, dependence, group sizes and the basis of any projection. Account for repeated measures and selection of axes or contrasts using the same group labels. Avoid confirmatory claims from a separation optimised on those labels without appropriate validation. Record the software, version, parameters and reproducible code, including custom implementations.

### Small check for binary, within-passage co-occurrence

Suppose two subcodes of A both occur with X and Y in one passage. A second passage from the same participant contains A and X. With nodes A, B, X and Y and one count per pair per passage, the vector in order AB, AX, AY, BX, BY, XY is `(0, 2, 1, 0, 0, 1)`. Its length is `√6`. A display limited to AX, AY, BX and BY still shows AX as `2/√6` when the full network was normalised. Excluding XY before normalisation would change it to `2/√5`. A separate participant with X alone contributes no pair. Do not create an edge across participants to resolve a zero vector.

## Interpret the result

- Name both codes, the source, the comparator and the observed difference. Explain what participants described in the relevant passages and whether the pattern reflects many participants or repeated examples from a few. A normalised weight measures relative prominence under the chosen coding and window rules. It cannot establish participant prevalence, proficiency, frequency of classroom practice, temporal order or causation.
- Test consequential alternatives where justified, such as another defensible window, stricter code inclusion, counting a pair once per participant or leaving out one independent unit at a time. Recompute affected steps, including normalisation. Explain in words which conclusion changed or held and what concern the check addresses. A stable ranking alone provides no test of significance.
- For [mixed methods](mixed-methods-integration.md), return to supporting and contrasting passages. Distinguish the observed co-occurrence from a theme that may explain it. Record differences in prompts, recall or opportunity to mention a code as limits on comparison. Silence alone cannot explain why a connection was rare.

## Sources

Use Shaffer, Collier and Ruis (2016) for the methodological rationale and modelling steps in the [ENA tutorial](https://doi.org/10.18608/jla.2016.33.3). The [rENA manual](https://cran.r-project.org/web/packages/rENA/refman/rENA.html) documents its implementation. Check the actual software version and window settings. The worked example illustrates one specified model and does not prescribe defaults.
