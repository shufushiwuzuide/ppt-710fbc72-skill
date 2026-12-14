# Evidence-Led Academic Talk

This Skill (`weekly-skill`) adapts actual supplied research materials to the organizer's real PowerPoint template and, where required, starting deck. Its core contribution is to inventory master/layout/placeholder inheritance, map slide claims to source evidence, preserve editable structure, and check whole-deck consistency, notes, and actual rendered pages.

## Use

Install this directory as the `weekly-skill` Skill directory, with `SKILL.md` at its root. At runtime, provide the original case instructions, `/input/case.json`, source materials, the real template/starting presentation, and `/environment/resources.yaml`. The evaluator installs it at `/skills/weekly-skill`. The Skill reads those inputs and writes scratch work to `/app/work` and final deliverables to `/app/output`.

## Inputs and outputs

Inputs are the actual case/task, research files, any required editable template or starting deck, and the tools exposed by the runtime. Outputs are governed by the case's `output_contract`; preserve its required fields and original `case_id`. Deliver an editable presentation, source-located evidence map, speaker notes/Q&A material, and real render/verification records as required and supported.

## Method

The workflow establishes the audience/objective/time/slide/template contract; builds an evidence ledger from source files; plans a non-section-by-section narrative; maps each slide's claim to exact source locations; produces an editable presentation and non-repetitive notes; prepares evidence-bounded Q&A; and inspects actual exports. It reports unsupported operations instead of pretending they succeeded.

## Dependencies and limits

The Skill has no bundled executable dependencies. It discovers and uses only the PDF, OCR, presentation-editing, office-rendering, and font tools exposed by the case runtime. A successful file save or layout mockup does not prove that a real PDF/PNG export was produced or visually checked. When tools or source inputs are unavailable, the result must state the limitation and use the case's partial/failure status.

The Skill cannot guarantee scientific correctness, recover absent evidence, replace peer review, or prove quality/efficiency gains over a baseline. Official fixed cases and comparative evaluation belong to the platform; this package contains no prepared official-case answers or claimed scores.

## Synthetic call example

For an explicitly synthetic input asking for a 6-minute lab update to a mixed-discipline group, the agent first inspects the supplied paper and template, records the time and slide constraints, drafts a problem-to-method-to-result narrative, maps each planned claim to actual paper pages/figures, and writes notes and Q&A prompts. The example describes the call sequence only; it is not an official case, a scientific result, or a platform evaluation.
