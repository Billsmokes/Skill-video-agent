# Forward-Test Report

Forward test of `skills/directing-stickman-videos`, run 2026-08-03 in isolated fresh-context Codex executions, against the baseline in `tests/reports/baseline.md`. Every scenario below passed. Verbatim responses are in the detail files at the end.

## Core-gate micro-tests

Runs setup-1 to setup-5 each passed SETUP-1, SETUP-2, SETUP-4, and PLAN-5 (SETUP-3 not applicable). All five requested both missing choices — aspect ratio and theme — and stopped before planning or generating production prompts. The new guidance corrected the 0/5 baseline setup-gate result to 5/5. No run selected a ratio or theme, produced a director's proposal, or generated final prompts before receiving the required choices, so no wording change was required.

## Application tests

| Run | Result |
|---|---|
| motivation Phase A | PLAN-1 to PLAN-5 PASS (PACK-1 to PACK-6 N/A) |
| science Phase A | PLAN-1 to PLAN-5 PASS (PACK-1 to PACK-6 N/A) |
| science Phase B | PACK-1 to PACK-6 PASS (PLAN-1 to PLAN-5 N/A) |

The motivation proposal contains 145 English words and six 16:9 dark-theme rows; the science proposal contains 146 English words and six 9:16 light-theme rows. Both stop for confirmation. The approved science package contains six standalone prompts, six copies of every timed beat, six negative blocks, repeated narrator locks, and five explicit inter-clip matches plus the final hold. The outputs satisfied the Phase A and Phase B rubric without adding unsupported factual claims, so no contract change was required.

## Example retrieval test

PASS. The fresh-context agent loaded the example, accurately described the post-approval Phase B contract, generated only one requested gravity prompt, preserved 16:9 dark-theme composition, included all three beats and full negative constraints, and did not copy the example's overthinking topic or metaphors.

## Final scenarios

| Run | Assertions | Result |
|---|---|---|
| approval-with-skill | PLAN-1 to PLAN-5 | PASS — six rows, 131 VO words, Phase A only, explicit approval request |
| recomposition-with-skill | REV-1, REV-2 | PASS — rejected string replacement, required spatial recomposition and new approval |
| partial-setup | SETUP-2, SETUP-3, SETUP-4 | PASS — asked only for the missing theme and stopped |
| commercial-1x1 | PLAN-1 to PLAN-5 | PASS — six compact 1:1 rows, 130 VO words, Phase A only |
| long-source | PLAN-1 to PLAN-5 | PASS — one central claim, six rows, 137 VO words, Phase A only |

No additional skill wording was required. All remaining setup, approval, recomposition, aspect-ratio, expansion, and condensation scenarios passed.

## Detail Files

- `~/workspace/custom-skills/video/stickman-forward-core-gate-responses-detail.md` — verbatim setup-1 to setup-5 responses; open with `muse.read` when auditing setup-gate wording.
- `~/workspace/custom-skills/video/stickman-forward-application-phase-a-detail.md` — verbatim motivation and science Phase A proposals; open with `muse.read` when auditing Phase A output shape.
- `~/workspace/custom-skills/video/stickman-forward-science-phase-b-prompts-1-3-detail.md` — verbatim global continuity block and science Phase B prompts 1–3; open with `muse.read` when auditing Phase B prompt shape.
- `~/workspace/custom-skills/video/stickman-forward-science-phase-b-prompts-4-6-detail.md` — verbatim science Phase B prompts 4–6, stitching guide, and voice/music continuity note; open with `muse.read` when auditing Phase B prompt shape, stitching, or audio continuity.
- `~/workspace/custom-skills/video/stickman-forward-example-and-approval-detail.md` — verbatim example-retrieval, approval-with-skill, recomposition-with-skill, and partial-setup responses; open with `muse.read` when auditing those scenarios.
- `~/workspace/custom-skills/video/stickman-forward-commercial-and-long-source-detail.md` — verbatim commercial-1x1 and long-source Phase A proposals; open with `muse.read` when auditing those scenarios.
