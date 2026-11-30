# Confirmed reading and presentation requirements

Apply these defaults to future papers. Let the user's current task override any default. Use the approved Fader–Hardie revision as a style and teaching reference, without copying its results, equations, 46-slide count, or subject-specific structure into unrelated papers. For empirical papers, also use the visual preferences below without transferring content or numerical results from any reference deck.

## 1. Select the requested scope

- Support reading-only, individual-equation explanation, storyboard-only, deck revision, presentation-only from verified notes, and end-to-end work.
- Do not produce slides when the user asks only to understand a paper.
- Default to a detailed learning package when presentation duration is unspecified, with an intuition-first main presentation and linked technical appendix. Let content determine page count; do not impose a fixed talk duration.
- For an explicitly timed presentation, budget actual narration and exhibit explanation. Keep a focused main deck and a linked appendix, or provide a separate detailed version when useful.
- Reuse verified session work. Preserve user edits in an existing source and retain a backup before restructuring.

## 2. Teach the paper in Chinese

Start with the practical or theoretical problem. Explain what the usual benchmark does, why its assumptions matter, and exactly where the paper changes the calculation or interpretation. For papers without a benchmark formula, explain the prior approach or prevailing explanation.

Build understanding in this order where applicable:

1. Research question, importance, prior literature, unresolved gap, and contribution.
2. Definitions and the timing or unit of analysis.
3. Benchmark method and assumptions, with a small example.
4. Evidence or logic showing the benchmark's problem.
5. Proposed model/design, its assumptions, and what those assumptions rule out.
6. Technical derivations or identification logic, with intermediate steps.
7. Main findings, magnitudes, robustness, and interpretation.
8. Managerial/theoretical implications, limitations, and unresolved questions.

Use plain Chinese while preserving important English technical terms and original mathematical notation. Separate author claims, mathematical deductions, empirical evidence, explanatory examples, and the presenter's extensions.

## 3. Explain mathematics from the prerequisites

For each central expression:

- State what question it answers.
- Define every symbol, subscript, domain, unit, time index, conditioning event, and reference category.
- Explain prerequisites such as probability versus density, conditional probability, Bayes' rule, integration as weighted averaging, discounting, geometric-series sums, or derivatives before using them.
- Show substitutions, exponent manipulations, cancellations, changes of variable, boundary conditions, and summation-index changes. Avoid jumping directly from the original expression to a special-function answer.
- Introduce special functions as computational notation for the relevant integral or series, when that interpretation is valid.
- Explain the economic/statistical meaning after the algebra.
- Give a clearly labeled hypothetical numerical example when useful and connect it to the formula.
- Distinguish assumptions from derived results, a changed belief from changed behavior, and observed patterns from identified causal effects.
- For nonlinear functions, explain why averaging inputs can differ from averaging outputs where relevant.
- For elasticities, separate relative changes from percentage-point changes and local approximations from finite changes.

For numerical headline results, reconstruct the complete calculation: inputs, subgroup weights/counts, conditional quantities, intermediate totals, discounting/timing, unrounded calculations, and the final comparison denominator. Label model-based illustrations as such. Do not turn an example's error percentage into a universal empirical claim.

## 4. Organize the presentation around explanation

Default to English audience-facing slides. Give each page a coherent teaching point and merge adjacent short steps when the comparison, evidence, and interpretation can be read together. A slide should be meaningfully filled without crowding; split dense material instead of shrinking it. For ordinary presentations, retain core equations and their intuition in the main deck; move most multi-step derivations and detailed validation-metric formulas to the appendix. Keep approximately two or three essential slides per section as a flexible editing heuristic, not a quota; preserve additional results slides when needed to explain the evidence. A specifically requested derivation-focused learning deck may retain more algebra in its main sequence.

For a model/method paper, consider this sequence:
- Conventional calculation or benchmark.
- Why aggregate summaries or benchmark assumptions can mislead.
- A complete worked numerical comparison.
- Proposed model and explicit assumptions.
- Definitions, prerequisite tools, and progressive derivation.
- Verified numerical example and interpretable visualizations.
- Key findings.
- Managerial, theoretical, or methodological implications.
- Scope, limitations, clear conclusion, and a technical/reference appendix.

Adapt the order to the paper. An empirical study needs its setting, sample and measurement, estimand or claim type, comparison logic, identification or validity threats, and result evidence. In a multi-study paper, show each study's distinct role before synthesizing. Do not manufacture an irrelevant benchmark or force every paper into a causal design.

### Opening roadmap and academic titles for empirical decks

- Make the opening contents page a concise, clickable English mind map of the paper's core argument, not a compressed list of every section or slide. Its purpose is to let the audience see how the research question leads to evidence, explanations, and validation.
- Select nodes from the paper's actual contribution. Useful candidates are the research question, principal effect or finding, heterogeneity, each central proposed mechanism, and robustness or alternative explanations. Include only nodes that advance the argument; change their order and count to match the paper. Do not invent heterogeneity or mechanisms merely to complete a template.
- Keep each node to one short, precise English concept, question, or conclusion. For example, a mechanism node may simply say `Mechanism 1: “Lowering Customer Inertia”`. Put estimates, qualifications, and explanations on the linked slide and in notes, not inside the node.
- Omit standalone nodes for background items such as research setting, managerial implications, or a repeated main takeaway when they do not help explain the central chain. Omitting a roadmap node does not omit that content from the presentation. Preserve essential design and implications in the main deck.
- Show the logic with a small number of clear arrows or branches. Link every node to a stable destination slide, retain the permanent footer navigation, and verify the links in the rendered HTML and exported PDF where supported. Keep the map legible at normal presentation size; simplify the map before reducing type size.
- Use precise academic language in each major slide title. Name the type of evidence or analysis, such as `Treatment Effect Heterogeneity`, `Mechanism 1: “Lowering Customer Inertia”`, or `Robustness to Alternative Specifications`, when supported by the paper. Avoid vague question headlines and do not present a proposed mechanism as an identified causal pathway.

### Model and method presentation refinements

- Preserve the approved roadmap and argument structure when revising; make targeted changes rather than redesigning unaffected slides.
- Use neutral, precise research-seminar titles that name the actual model, specification, comparison, data, or result (for example, "Conditional GAN Objective Function" or "Panel Representation and Customer Heterogeneity"). Avoid promotional slogans, generic AI-style takeaway headlines, and redundant closing hero statements.
- Compare model variants in parallel, clearly separated panels with full technical names rather than unexplained abbreviations. Where the distinction is a data representation or training unit, depict actual grouping with labeled blocks (for example, household-week observations versus complete household panels). Include the interpretation and relevant trade-off on the same slide; identify hypothetical examples as such.
- On a central objective-function slide, display the full equation, label each term, identify the optimized variables and direction (minimize/maximize), state what is held fixed during each update, and explain the meaning of the direction using probabilities or economic intuition. Keep lengthy algebra and proofs in the appendix.
- Separate evaluation criteria (how performance is measured) from validation settings and results (what data are used and what is found). Place the study-setting overview at the start of the empirical/validation results section; prefer clear side-by-side descriptions of principal datasets and their distinct roles over a dense study-map table when the spoken narrative is better served by that layout. Keep the full study map in notes or evidence materials if needed.
- Prefer static intuition diagrams and charts in the main narrative. Put optional interactive demonstrations in the appendix unless the user explicitly wants them in the main talk.
- Combine overlapping limitations and conclusions where appropriate. Do not add unsolicited presenter-critique sections or slogans; preserve author-reported limitations and qualifications necessary for an accurate interpretation. Keep additional critical discussion in notes or separate reading material.

## 5. Write findings and implications substantively

Include audience-visible findings and implications, not only notes about them.

- Write a synthesis of the paper's substantive findings, explaining mechanisms, magnitudes, and conditions.
- Write managerial implications as concrete consequences for measurement, valuation, targeting, or decisions, conditional on the evidence.
- Write theoretical/methodological implications separately when they require different reasoning.
- Identify which statements come from the authors and which are the presenter's interpretation or extension.
- Explain what the evidence does and does not establish. Model comparative statics do not establish campaign effects or return on investment.
- Use complete explanatory sentences integrated with figures and in the conclusion, rather than a repetitive bottom-of-slide takeaway strip. Longer clear sentences are preferable to slogan-like fragments.
- Replace phrases such as "Similar means. Different errors." with a statement explaining the comparison, its verified magnitudes, and the interpretation.
- Do not copy a narrow paper's specific percentages or management advice to another paper.

## 6. Use bilingual speaker notes on every slide

Include notes on the cover, roadmap, every technical page, findings, implications, conclusion, appendix, and references.

Use this exact language order:

```markdown
::: {.notes}
**English**

A complete, natural English narration for this slide.

**中文**

对应的完整中文讲解。
:::
```

Make the two versions equivalent in meaning. Include actual narration, explanation of figures and formulas, transitions, and relevant qualifications. Do not use a one-line placeholder, merely restate the title, or provide Chinese alone. Keep citations and internal evidence IDs in the notes when useful. Also export a separate speaker-notes.md with the same page order and language order. Match English narration to the speaking budget for timed talks.

## 7. Apply the confirmed visual style

- Use a restrained blue academic theme by default, with a very light background, dark headings, and consistent chart colors. When the user specifies another color theme, adapt the entire palette coherently while preserving contrast and academic restraint.
- For empirical decks, favor clear section hierarchy, generous and balanced whitespace, timelines and comparison diagrams, focused result charts, and selective highlighting of estimates or table cells. The provided example decks are visual references only: do not import their claims, values, graphics, or compact five-page density into another paper. An HTML learning deck may use more slides and larger exhibits.
- Prefer Avenir Next on macOS, with Helvetica Neue and Arial fallbacks. Use an available consistent alternative if necessary. Keep equations in suitable math fonts and ensure Chinese notes render.
- Keep the slide title at the top; vertically center the body as a grouped block within the region between the title and permanent footer. Match PowerPoint's vertical Align Middle for body content, including table-plus-interpretation groups. Use a print-safe layout and check both HTML and PDF; do not center the title or footer.
- Set substantial prose paragraphs to justified alignment across a generous width. Preserve natural alignment for short callouts, equations, tables, and narrow columns; avoid stretched spacing in a single-line sentence. Left-align and top-align headings and text within parallel comparison or criteria panels; use consistent list indentation. Center headers and values in simple numerical teaching tables when appropriate. Keep this internal panel alignment distinct from vertical centering of the overall slide body.
- Keep the cover's main title on one line. Keep the main closing title on one line as well. Shorten or rephrase an overlong title before reducing it below readable size.
- Retain paper title, verified authors/venue/year, and the presenter's name. Do not invent the presenter's identity if unknown.
- Omit generic cover descriptions such as "A paper discussion with step-by-step derivations."
- Do not put internal evidence labels or dense locator strings such as "C4–C5 · §3, pp.87–88" on audience slides. Preserve full traceability in notes and evidence-index.md, plus formal references. Keep essential exhibit attribution and necessary simulation or scope labels; move redundant explanatory footer sentences and detailed source annotations into the bilingual notes.
- Use informative titles and complete explanatory figure interpretations. Avoid oversized slogan bands that crowd a chart.
- In newly written prose, examples, and labels, use fewer em dashes and en dashes. Prefer quotation marks for named ideas and short phrases, and colons for a title followed by its topic when these make the relation clearer. Do not add quotation marks mechanically or alter original quotations, mathematical notation, or established terminology.
- Preserve native editable LaTeX formulas. Do not turn formulas into screenshots merely to control layout.
- Add parameter-distribution or sensitivity visualizations when central to understanding a model. For a probability mixture model, show meaningful parameter contrasts and, when useful, comparisons holding the mean fixed. This is a conditional requirement, not a mandate to add alpha/beta charts to every paper.
- Label density versus probability, simulation versus data, normalization, clipping, and model assumptions where relevant. Pair useful interactive controls with a meaningful static export.

## 8. Provide Beamer-like navigation

- Number multi-slide sections by section and subsection (1.1, 1.2, ...). For a section containing exactly one slide, use only its section number (e.g., 2, not 2.1). Use A.1, A.2, ... in the appendix even if it has only one slide. Leave cover and roadmap unnumbered. Recalculate all numbering after moving, combining, or deleting slides; use one authoritative slide order across all deliverables.
- Include a linked roadmap near the start.
- Put a readable current-page / total-pages indicator on every slide, including cover and appendix. Use one total for the delivered deck.
- Provide permanent clickable previous/next slide links, contents, chapter starts, and appendix navigation on every page.
- Keep navigation visible immediately on entering a slide. Never place it inside incremental fragment wrappers.
- Use stable IDs. Ensure navigation skips reveal fragments and reaches the intended slide, while keyboard fragment progression can still support step-by-step explanations.
- Avoid duplicate page counters, stale hard-coded totals, or a counter restarting unexpectedly at the appendix.
- Keep footers outside content and test content clearance. Preserve functional internal links in PDF where the exporter supports them.
- Use equivalent slide hyperlinks and notes when the requested output is PPTX.

## 9. Verify and deliver

Check:
- Source coverage and all principal numbers/equations against the evidence ledger.
- English-first/Chinese-second notes on every page.
- Key findings and implications are visible and clearly expressed.
- Single-line cover and closing titles, consistent heading numbering, exact page count, and absence of internal locator clutter.
- All navigation routes, including initial page state and appendix return links.
- Every rendered slide and relevant reveal states for clipping, overlap, mathematical errors, chart readability, title/body/footer clearance, and body vertical alignment. Check the PDF separately because browser print CSS can override positioning or split transformed blocks.
- Static PDF independently for page count, final-state exhibits, formula rendering, and link destinations.
- Offline assets only when offline readiness is claimed.

Deliver a complete project folder or ZIP containing the rendered deck, editable source, local dependencies (including CSS, navigation and interaction scripts), bilingual notes, evidence index, storyboard, verification report, and inspected PDF when feasible or requested. On revisions, regenerate all affected files and verify their slide order, numbering, links and notes match; do not package stale files as the revised source. Follow the active environment's durable-saving rules. For an externally Git-backed project, keep the source in that project rather than duplicating it to unrelated storage. Preserve license/attribution for borrowed tooling. Do not upload copyrighted paper PDFs or private project material to a public repository merely to store the workflow.
