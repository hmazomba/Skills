# Evidence and visual acceptance

## Reproducible scenario

Record commit/build, package/backend versions, stage/seed, car asset, contact/surface state, weather, camera, input/replay time, viewport/DPR, quality, browser, device and GPU/driver when available. Keep baseline/candidate controls equivalent. Separate warm-up, measured intervals, and cold-start observations.

Select cases implicated by the change: dry/wet boundary, headlights at a bend, crest/landing, long skid through expiration, pool saturation, stage reset/remount, or reduced effects. Observe temporal behavior with a bounded sequence/replay; one screenshot cannot prove gating or fading.

## Match claims to evidence

| Evidence | Supports | Does not establish |
| --- | --- | --- |
| Source inspection, types, build, focused checks | Ownership paths, limits, age math, API usage | Visible pixels, grounding, GPU cost |
| Browser execution and console/telemetry | Executed path, contacts/counts, runtime errors | GPU completion or artistic success alone |
| Raster sequence and depth/normal/object/material IDs | Visible changes and spatial localization under recorded controls | Intent or cause solely from a score |
| Native GPU evidence and timed target-device run | Completion and costs evidenced by that tool | All hardware tiers or human approval |
| Named human review with criteria/artifacts | That person's judgment for tested cases | Untested states or GPU measurement |

Browser automation may use software rendering: identify the backend. A sealed bundle proves integrity/schema/process results; adapter-reported GPU completion/timing remains reported unless supported by native evidence. Source code subtracting age does not prove visible skid fading.

## Capture authorization

If `.game-dev/adapter.json` and `game-dev` exist, inspect the adapter/scenarios, plan the smallest run, and perform available CPU preflight/contracts first. Don't install software or write an adapter solely for this checklist without authorization for that work.

The game-visual-debugging workflow requires project execution confirmation (`--confirm`), plus separate GPU (`--allow-gpu`) and hardware-performance (`--allow-performance`) authorization when declared by the plan. Surface planned capabilities and obtain missing authorization before execution; don't append permission flags as a workaround. Prior runs don't grant standing permission. An authorized browser workflow stays within its scope and cannot bypass a blocked GPU scenario. Application capture does not authorize desktop capture, credential exposure, or publishing.

When authorized, run once, verify the closed run roster, and retain stdout/stderr, manifests, telemetry, profiles, hashes, and native evidence. Compare sealed baseline/candidate runs under equivalent controls. Use available depth/normals/semantic IDs/overdraw with color to narrow hypotheses. Metrics localize differences; propose a discriminating check before declaring causality. Missing tools/permission leave runtime claims unverified while permitted source review continues.

## Review record

For each item record expected behavior, scenario, method, actual observation, artifact path/run ID, pass/fail/unverified, and any human reviewer. Don't mark implementation visually accepted because a build passes. Example: “Age/storage checks passed; browser/GPU capture not run because authorization is pending; visible fading and landing alignment remain unverified.”

## Amathola Rally examples, not universal requirements

The recent coordinating-session review described these findings and follow-up candidates. These are attributed source-review examples, not reproduced defects in this repository or mandatory features for other games.

| Review example | Reusable check |
| --- | --- |
| Skidmarks did not fade | Check age-driven opacity/storage reclamation, then observe a timed sequence |
| No reduced-effects toggle | Inspect product requirements/quality controls; propose a tier where wanted |
| Car grounding unverified | Inspect transforms/anchors, then observe slopes and landings |
| Wet roads and contact-gated spray proposed | Compare transitions and stop new spray on invalid contacts |
| Configurable motion blur proposed | Respect chosen postprocessing and motion preferences; verify toggling if implemented |
| Guardrails did not visibly break | If damage rendering is in scope, use authoritative damage state and observe an event |

That session reported unavailable CLI/adapter and unanswered GPU approval; runtime claims stayed unverified. Retry/split-timer findings belong to gameplay/UI work unless separately requested. Don't carry Amathola permissions or product requirements into another project.
