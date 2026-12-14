---
name: weekly-skill
description: Adapt supplied research materials and an actual PowerPoint template or starting deck into a source-traceable, editable academic presentation. Invoke for academic PPT template migration, layout/placeholder inheritance, font/color and figure adaptation, whole-deck consistency, fixed slide/time constraints, evidence mapping, speaker notes, or rendered export verification. Preserve the supplied master/layout structure where possible and report unsupported operations honestly.
---

# Evidence-Led Academic Talk

## Purpose and boundaries

Turn the actual research materials and organizer instructions into a concise, editable academic talk. Solve the content-organization problem: decide what this audience needs to understand, in what order, with how much evidence, and what should remain in Q&A backup. Do not turn the paper's section order into slide order by default.

This Skill does not perform peer review, create missing research findings, redraw scientific data, or infer facts from a topic label. Never invent a value, source location, audience requirement, template rule, software capability, render result, or benchmark score. If an input is missing or ambiguous, continue only where safe and disclose the affected work.

## Runtime contract

- Read `/input/case.json`, `/input/task.md`, all actual case materials, and `/environment/resources.yaml` before planning. Treat the case and task as authoritative.
- Treat organizer-provided scientific materials and frozen rubric/criteria as immutable evaluation inputs. Do not rewrite, replace, supplement, or infer their contents; distinguish task instructions from source evidence and report any conflict without changing the frozen material.
- Identify the exact `case_id` and preserve every field, name, nesting requirement, and type in the case's `output_contract`. The final `result.json` must include the original `case_id` and all contract-required records. The contract is authoritative: add extra fields only if permitted; otherwise put supplemental records in clearly linked sidecars. Do not substitute a generic schema for the supplied contract.
- Work in `/app/work`; put final deliverables in `/app/output`. Do not write to `/input`.
- Use only tools and software actually available in the runtime. Check their versions where possible.
- Submit the actual Skill behavior, not prepared answers for official cases. Do not include hidden tests, official-case outputs, whiteboards, or invented evaluation evidence in this Skill package.
- The evaluator loads this Skill as `/skills/weekly-skill/SKILL.md`. Follow these instructions for the current case; do not spend time searching for another Skill location or trying to install dependencies unless the task/runtime explicitly requires it.
- **Time-critical first action:** inspect `case.json` for the actual `output_contract`, `case_id`, and required output paths. Immediately create `/app/output/result.json` with every required top-level field, correct types, original case ID, and honest `partial`/in-progress state before lengthy source analysis or presentation generation. Do not guess the schema; copy its shape and required keys from the case. Keep this file valid JSON and update it incrementally.
- The per-case execution budget is finite (the task specifies 900 seconds). Reserve time for final JSON validation and artifact checks. Prioritize in this order: (1) valid contract-shaped `result.json` with all required keys; (2) a genuine editable presentation following the fixed task; (3) source-located content/evidence map and notes; (4) real PDF/PNG exports and inspection. Do not let optional exhaustive analysis, repeated tool discovery, or a stalled export consume the whole budget. If time is running short, save an honest partial result and available editable artifact, list omissions in `exceptions`, and stop.

## Workflow

### 1. Establish the talk contract and inventory

1. Read the complete task and case JSON, including the full output contract. Record the requested report objective, audience and assumed prior knowledge, language, duration, whether Q&A is included, exact/minimum/maximum slide count, required sections, template/master, starting deck, citation rules, and required output formats. First create the contract-shaped result skeleton as specified above.
2. Inventory every input file. Open the actual paper, supplements, tables, figures, template, and starting deck as appropriate; filenames alone do not establish contents or roles.
3. Inspect `/environment/resources.yaml` and the available runtime for PDF extraction/rendering, OCR, presentation editing, office export, and font inspection. Prefer already-installed tools. Do not assume LibreOffice, Microsoft Office, `python-pptx`, OCR, or network access exists.
4. If requirements conflict, follow the case/task's explicit priority. Record the conflict and its resolution in the result. If a required input is absent, do not silently replace it with a generic template.

Create a compact input inventory and talk contract under `/app/work`. Include exact constraint values, source filenames, file hashes when available, actual tool/version observations, and unresolved questions. Keep this inventory concise; it is a working record, not a substitute for reading the sources.

### 2. Read and structure the evidence

Read primary research sources directly. Use available extraction to find material; inspect page images for figures, tables, equations, special symbols, or extraction gaps when rendering is available. OCR and extracted text are fallible; visually verify any claim that depends on them. Under the fixed run budget, prioritize evidence actually used in the talk rather than attempting exhaustive extraction of irrelevant appendices.

Build an evidence ledger in `/app/work` with, at minimum:

- research question, motivation, and stated gap;
- study design, population/materials, methods, comparator, and outcomes;
- result values with units, denominators, uncertainty/statistical qualifiers, and the source location;
- authors' interpretation, limitations, and explicitly unresolved points;
- candidate claims, their evidence, and whether each is a reported fact, a transparent calculation, or an interpretation.

For every result used, preserve the exact source filename and a precise locator such as printed page plus PDF page, section/subsection, figure/table/panel, or paragraph. Keep source wording short but sufficient to disambiguate the evidence. Separate the authors' reported result from your interpretation. Do not estimate precise values from plot pixels unless the task explicitly authorizes digitization and the method and uncertainty can be reported.

Classify each proposed claim's evidence basis as directly reported quantitative evidence, directly reported qualitative evidence, a transparent calculation, interpretation, or unresolved. This is a traceability label, not a substitute for scientific appraisal. Phrase claims no more strongly than their source supports: an association is not causation, a measured difference is not proof of mechanism, and statistical significance (when reported) does not establish practical importance. Keep unresolved or conflicting claims out of slide headlines unless the uncertainty itself is the point.

For every numeric slide statement, verify the displayed value, precision, unit, denominator, comparator, and qualifier against its cited source. Keep a short supporting quote that contains the value and needed context. If a value is calculated from source values, show the calculation and operands in the evidence record. Do not normalize away meaningful precision (for example, changing `1.40` to `1.4`) or turn absent/null information into zero.

If sources conflict, map both claims and explain the conflict. If a source is unreadable, identify which conclusions are affected. Do not fill gaps from general knowledge.

### 3. Design a constrained narrative

Before authoring slides, draft a slide plan in `/app/work`. State one central answer to the talk objective and a narrative arc that connects the problem/gap to the approach, decisive evidence, bounded interpretation, and implication or next step. Reorder or omit paper sections when needed to serve the assigned audience.

For each planned slide record:

- slide number and an informative, claim-bearing title;
- one primary claim and its type (reported fact, calculation, or interpretation);
- intended audience takeaway and why the slide belongs at this point in the story;
- minimum evidence needed, exact source locator(s), and evidence caveat;
- evidence-basis label and wording strength appropriate to that evidence;
- visual choice and source asset, or why no visual is preferable;
- transition into the next slide and planned speaking time.

Treat slide count, duration, and template as hard constraints. Match the exact count when required; never add backup slides if that would violate the count. If no count is specified, choose the smallest count that closes the objective without dropping essential methods, decisive evidence, or limitations. Allocate time to slides, verify the sum against the stated speaking-time budget, and explicitly exclude Q&A only when the task does. Estimate whether the notes can be spoken in the allocated time at a plausible rate for the language and audience; revise dense slides instead of relying on a universal words-per-minute constant or timing percentage.

Adapt emphasis to evidence about this audience, not stereotypes. Explain only the terms the audience needs, spend background time in proportion to the stated objective, and anticipate the audience's likely decision or challenge. If audience details are absent, state the assumption and avoid presenting it as a fact.

### 4. Build the editable presentation

#### Template fidelity gate

Before authoring, inspect the actual template and any required starting deck, not a screenshot or filename. Use available presentation or office inspection tools to inventory:

- slide dimensions and orientation; theme colors and theme fonts;
- every master and layout name/ID, placeholder type/index, and placeholder geometry;
- recurring logos, title/footer/page-number elements, background graphics, and their inheritance source;
- existing slides and content that must be retained, replaced, or adapted.

Record this inventory and source file hashes in `/app/work`. Choose a layout for each slide by semantic role (title, section divider, text-plus-figure, comparison, methods, conclusion), and record the actual layout/master identifier used in the evidence map or a linked template map. Prefer native title/body/chart placeholders so master formatting is inherited. Do not imitate the theme by drawing a new background, paste a full-slide screenshot, or claim template use merely because colors and fonts look similar.

If a needed layout or placeholder is absent, do not silently substitute a different deck or invent a layout that appears native. Use the closest existing layout only when its geometry supports the content; otherwise make the smallest transparent adaptation, preserve master/theme relationships, and log exactly what was added or changed. If a provided starting deck is to be adapted, edit a copy and preserve required slides and elements; do not rebuild from a blank file.

Keep the fixed slide count exact. Before reducing font size, shorten or restructure text, split content only if the count allows it, or move detail into permitted speaker notes. Never make text unreadable to force-fit. Preserve chart aspect ratio; crop only when removed regions are non-evidentiary and the crop is documented. Keep axes, legends, units, and uncertainty visible. Do not replot source figures from guessed values.

Apply layout rules across the entire deck, not only its opening slides. Check repeated title, footer, page number, margins, font hierarchy, and figure sizing across all slides. Use the template theme's fonts/colors where possible. When a required font is unavailable, identify the actual fallback, inspect the rendered result, and report affected slides; do not claim font embedding or substitution safety without checking.

Use the actual provided template and starting deck when required. Preserve its master, theme, layout intent, logos, required footer, and existing content that the task says to retain. Do not replace a supplied template with a visually similar deck. If the required deck cannot safely be edited with available tools, preserve it and report the limitation rather than claiming compliance.

Use editable native text, shapes, and tables where practical. Insert original figures without distorting them or changing their scientific meaning. Label a schematic as a schematic; never present it as measured evidence. Keep each slide focused on one primary claim, with only the evidence needed to support it. Retain units, denominators, comparison groups, uncertainty intervals, and statistical qualifiers. Use citations on slides where practical and maintain the full page-level mapping separately.

Write speaker notes that help a presenter explain the evidence, not repeat slide text. Notes should add the reasoning, transition, important qualifier, and likely question response. Keep Q&A preparation keyed to exact slide/source locations. If native notes are unsupported, create a separate notes file keyed by slide number and title.

### 5. Create the evidence map and records

Create `evidence_map.json` or an equivalent machine-readable table with one entry per slide. Include:

- slide number, title, primary claim, and claim type;
- exact source filename and locator for every factual primary and supporting claim;
- supporting value/passage, units, denominator/comparator, and uncertainty where relevant;
- evidence strength/caveat and any interpretation boundary;
- visual asset identifier, type, and source locator, if used; retain original and crop hashes when obtainable;
- corresponding speaker-note location or confirmation that notes are embedded.

Also create a human-readable evidence map when the machine-readable format is not easy to review. Record the source deck/template, actual authoring and export tools/versions when observed, material changes, and actual verification steps. Preserve source/template hashes when available and record the output deck's identity/hash after finalization so reviewers can match the evidence map and render report to the delivered file. Distinguish completed, failed, and not-run checks.

### 6. Prepare evidence-bounded Q&A

Prepare concise, source-grounded answers or answer outlines for the most relevant likely questions about:

- mechanism or causal interpretation;
- study design, sample, measurements, and analysis;
- comparator, effect size, uncertainty, and alternative explanations;
- generalizability and limitations;
- what evidence would change the conclusion or what remains unknown.

For each, identify the supporting slide and source location. If the material cannot answer a question, say so directly and do not improvise. Put backup material in a separate note unless the task explicitly allows backup slides within the fixed slide count.

### 7. Render and verify

When an office/presentation renderer is available, export the editable deck to a real PDF and per-slide images, as requested by the task. Inspect the actual PDF/pages or images, not just the editable source or a layout mockup. Check:

- slide count, order, and task constraints;
- overflow, clipping, overlap, legibility, contrast, missing glyphs, and formula/symbol integrity;
- template/master, logo, footer, and citation preservation;
- figure/table identity, labels, aspect ratio, and readability;
- slide claims, notes, and evidence-map alignment;
- every numerical value, unit, denominator, comparator, and qualifier against its source;
- that speaker timing is plausible and sums within the stated limit.

Re-open or parse the final editable file if available. A source-file inspection, successful save, SVG mockup, or intended export is not proof of a real render. If the task requires previews and export or visual inspection is unavailable or fails, retain the editable work, mark the relevant check unverified/failed, and use a partial status if required by the contract. Never claim "visually verified" without inspecting the rendered pages.

### 8. Deliver and self-check

Place final deliverables under `/app/output` using names and formats required by the case. Where allowed and actually produced, include:

- editable presentation;
- real rendered PDF and per-slide previews;
- `result.json` preserving the exact original output-contract fields and `case_id`;
- machine-readable page-level evidence map;
- speaker notes if not embedded;
- source, template, tool/version, change, render, and verification records;
- Q&A preparation in the required form.

Before finalizing, confirm that the output directory contains no credentials, scratch files, prepared official-case answers, or unrequested private data. Validate `result.json` against the original contract, not a remembered or invented schema. Mark missing files, unknown facts, failed tools, and unperformed checks explicitly.

When the case contract includes fields named `case_id`, `status`, `editable_source`, `export_artifact`, `content_map`, `compliance_checks`, and `exceptions`, populate each exact field in the required type/shape; do not rename them or leave them absent. Point artifact fields to actual files using the contract's expected representation. Set `compliance_checks` from checks actually performed, and use `exceptions` to distinguish unavailable inputs, failed steps, and work not attempted. The case's own `output_contract` remains authoritative if its names or shape differ.

## Failure handling

- **Missing source or template:** do not infer its contents or claim template compliance; identify the affected deliverable and mark it partial.
- **Unreadable source, figure, or formula:** use only verified evidence, record the uncertainty and affected claims, and request a better source if interaction is available.
- **Contradictory evidence:** show the competing source locations; do not silently select one.
- **Insufficient time or output budget:** save a valid partial result early; prioritize the objective, decisive evidence, limitations, and traceability over decorative detail.
- **Unsupported editing, notes, or export:** use a clearly keyed companion file if permitted; otherwise disclose the unavailable capability and status.
- **Overflow or slide-count conflict:** simplify or move details to allowed notes/backup; do not shrink text until unreadable or violate a frozen slide count.
- **Unknown fields or case identifiers:** preserve the supplied contract exactly; do not invent an identifier or omit required fields.

## Completion gate

Do not report complete unless all applicable checks pass:

- Actual audience, objective, language, duration, slide count, and template constraints were followed.
- The story serves the talk objective rather than mirroring paper section order.
- Every substantive slide claim is supported by an exact source location and appropriate qualifier.
- Evidence type and claim wording do not overstate what the source establishes.
- Figures, values, units, denominators, comparisons, and uncertainty match the source.
- Notes add useful spoken reasoning and do not merely duplicate slide text.
- Q&A preparation is evidence-bounded and identifies unanswerable questions.
- The deck is editable; required exports were actually produced and inspected.
- The evidence map, source/change records, and `result.json` match the delivered files.
- Missing inputs, uncertainty, and failed or unperformed checks are disclosed.
