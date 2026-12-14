# Submission Notes

## Good task

Academic slide adaptation is not merely recoloring a deck. A useful workflow must fit a fixed research narrative into the organizer's actual template while preserving editable master/layout inheritance, source fidelity, legibility, and a verifiable export. This matters because visually plausible slides can still contain unsupported claims, distorted figures, clipped text, or a deck that does not actually use the required template.

## Good work

`SKILL.md` instructs an agent to read the real case contract and source files, inventory the real template and starting deck, plan a timed slide narrative, and map each slide claim and visual to precise source locations. It emphasizes native placeholders and layout inheritance, fixed slide-count compliance, non-distorting chart handling, whole-deck consistency, speaker notes, and actual rendered-page inspection. It uses only tools exposed by the runtime and requires limitations and failures to be reported rather than simulated.

Inputs are the platform-provided case/task, research materials, actual template and any required starting deck, plus the runtime resource inventory. Outputs follow the case's `output_contract` and are written under `/app/output`; the Skill does not embed answers for the official cases.

## Good effect

No official case run, baseline comparison, or measured quality/efficiency gain is claimed here. The platform supplies the fixed cases and performs the comparison. This local package is a Skill specification with an explicitly synthetic usage example, not evidence of successful execution. It must be evaluated in the official runtime before any performance claim is made.

## Verification status

- The downloaded challenge package identifies version 3 (`ARMI:2611.000103v3`) as ready.
- The official three-case Skill run has not been performed; no baseline comparison, measured quality/efficiency gain, or score is claimed. The platform runs the fixed cases and performs the comparison.
- Local checks confirm the package is text-only (5 UTF-8 files, 26.7 KB total; no binary documents) and within the Skill resource limits (≤50 files, ≤500 KB each, ≤2 MB total, no symlinks).
- `playground submit --dry-run` builds and validates the ARM bundle locally; it has not been submitted.
- Playground authentication is verified (`authenticated: true`). No account credential or API key is stored in any submitted file.
- The submission trace is a conversation record of the local finalization/verification session; the earlier interactive authoring session is not included in it.
- `GITHUB_URL.txt` lists `https://github.com/shufushiwuzuide/ppt-710fbc72-skill`. The repository is publicly reachable but currently empty, so the GitHub-link item is not yet satisfied: push the work there and confirm it is visible when logged out before final submission.
