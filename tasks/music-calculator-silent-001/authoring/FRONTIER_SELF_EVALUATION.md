# Frontier self-evaluation

The contributor ran the candidate on December 30, 2026 (UTC+8). The complete run was executed with Harbor 0.31.0, Codex CLI 0.180.0, GPT-6.3-Astra (xhigh), code execution enabled, and web search disabled. The Docker container used an internal, isolated network; the host-side model transport proxy was the model API route. The archived transport index records one successful WebSocket connection, 93 model turns, no web-search or image-generation tool events, and no transport error. The task files initially visible in /workspace consisted of the silent input.mp4; the video had 1,635 frames (54.5 s), one video stream, and no audio.

## Result

| Condition | Outcome |
| --- | --- |
| Full video, completed run (r2) | **0.0**, valid JSON, incorrect title: `なんでもないや` |
| Prompt-only negative control | 0.0; no video present, model did not write an answer. This is not counted as a second completed visual failure. |
| First full-video attempt (r1) | Interrupted by transport/API overload before answer; excluded from evidence of frontier failure. |

The completed run lasted 1,274.746 seconds (21 min 15 s), with 93 agent turns and 53 viewed intermediate analysis images. Recorded input/cached/output tokens were 9,266,497 / 9,083,752 / 33,787, respectively. The final answer was independently re-scored using the unchanged task verifier with the same rejected/unrecognized_title result. The contributor's private archive records Harbor oracle=1.0 and nop=0.0; independent local verification is reported separately.

## What the model attempted

The trajectory records frame extraction and key-region closeups; hand motion and inter-frame difference measurements; periodicity and duplicated-frame checks; dense optical flow and local key-motion analysis; and device-motion stabilization. It could identify repetitions and approximate tempo, but expressed uncertainty about the center calculator's pitch relationship to the others and which covered keys were actually struck. It chose an incorrect composition based on perceived timing and phrase structure. This is a substantive task failure, not a malformed output, timeout or batch-aggregation failure. Intermediate press and pitch estimates were not independently scored.

## Evidence integrity

- Input MP4 SHA-256: `52bbd84550f4b2886e8175bd0fa7520d869422c5b2892197dcf68a1acc8d1765`.
- Original author package SHA-256: `c9f8fe2877cdfb3d910b0e9da4aee42d845074539c9523a64b4dba6e09ee1f7f`.
- Original blind package SHA-256: `590b6fadecbcf2707cdedc315a9d70c40b7d13f5b54b27ab3efaf9a251ad35f7`.
- Archived ATIF trajectory SHA-256 (as reported by contributor archive): `ec730ad4f8bb817cd16e415bf7457ae0c7bc427519a01431d195a9d0b1048b0b`.
- The author-only `answer.json` and `report.json` records below are identical to the archived final answer and verifier report. The complete trajectory contains runner-specific logs and is preserved privately by the contributor; a sanitized record can be provided to reviewers if requested.

A failed model run establishes difficulty for that tested configuration, not a proof that every model fails or that every ambiguity in the task has been resolved.
