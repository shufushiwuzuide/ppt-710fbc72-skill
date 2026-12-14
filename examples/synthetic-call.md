# Synthetic Call Example (Illustrative Only)

This example describes an interface, not an official fixed case or scientific finding.

## Synthetic input

- Objective: explain one study's main result to a mixed-discipline lab.
- Audience: knows the broad field but not the study's method.
- Speaking time: 6 minutes, excluding Q&A.
- Slide count: exactly 5.
- Files: one paper and one supplied editable template.

## Call

In an Agent runtime where the Skill is installed, invoke `weekly-skill` and provide the original case instructions, case JSON, paper, editable template, and the runtime's resource/tool inventory. Example user request:

> Use `weekly-skill` on the supplied paper and template. The audience is a mixed-discipline lab; the speaking slot is 6 minutes excluding Q&A; the deck must contain exactly 5 slides. Follow the case's output contract and frozen criteria exactly. Do not invent evidence. Save scratch work to `/app/work` and final deliverables to `/app/output`. Inspect the actual template inheritance and, if a renderer is available, export and inspect the real PDF/pages.

## Illustrative output (interface only)

The Skill should produce a contract-shaped result referencing real files it actually created. A non-factual outline of that result is:

```text
status: complete only if all required outputs and checks actually pass; otherwise partial/failed per contract
editable presentation: [path to the created editable deck]
page evidence map: [path to map linking each slide claim to actual source locators]
speaker notes/Q&A: [embedded notes or path to companion file]
template record: [actual master/layout/placeholder inventory and per-slide layout mapping]
render record: [actual export paths, tools/versions, inspected checks, failures or not-run items]
sources: [actual source filenames and precise locations used]
uncertainty and change records: [actual unresolved evidence and edits]
```

These bracketed values are placeholders, not files, measurements, scientific claims, or proof that a render occurred. The runtime's actual `output_contract` controls the JSON field names and types.

No paper title, study value, figure number, or result is supplied here; none should be inferred or presented as evidence. This example is not an official case, test result, or performance claim.
