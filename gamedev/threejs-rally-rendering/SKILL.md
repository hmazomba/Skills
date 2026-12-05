---
name: threejs-rally-rendering
description: Engineer and review Three.js or React Three Fiber rally rendering, including surface transitions, weather lighting, vehicle grounding, contact effects, and visual performance budgets. Use for rally scene implementation or rendering regressions, rather than vehicle physics or general web UI.
---

# Three.js rally rendering

Translate requested visual behavior into a small rendering change with explicit ownership, bounded cost, and evidence appropriate to the claim. Preserve the game's handling, stage identity, art direction, and installed versions.

## Establish the contract

- Inspect package versions, scene entrypoint, physics-to-view data, asset conventions, renderer/composer, quality settings, and any local capture adapter. Do not transplant plain Three.js loops into R3F.
- Identify a repeatable scenario: surface, wetness, weather/time, vehicle state, camera, seed, quality tier, and target device. Take measurable budgets from the project; proposed defaults remain proposals.
- Read [implementation.md](references/implementation.md) for the subsystem being changed. Keep contacts and surface identity authoritative; visual interpolation must not silently change grip or collisions.

## Preserve rendering invariants

- One owner submits the final frame. In R3F, Canvas owns scheduling; useFrame updates refs and buffers. A composer or explicit render takeover must define ordering and cleanup. Keep hooks unconditional and inside Canvas context.
- Keep resource identities stable across ordinary renders. Clean up owned resources and subscriptions on replacement/unmount; never dispose shared loader-cache assets from an individual vehicle.
- Blend surfaces in stable world/track coordinates. Keep wetness, roughness, normal response, fog, exposure, and headlights coherent rather than hiding problems with brighter global lighting.
- Emit bounded effects from valid wheel contacts and surface state. Separate dust, spray, and smoke rules. Break skid trails across airborne frames, teleports, resets, and invalid contacts; age and reclaim storage.
- Verify GLB axes, units, pivots, wheel offsets, and asset corrections independently from physics transforms. Bound per-frame work and define reduced-effects behavior.

## Verify and deliver

Use [acceptance.md](references/acceptance.md) to select checks and record what each proves. Run relevant existing build/type/lint and focused behavior checks. Report source inspection, browser execution, GPU evidence, and human assessment separately; unperformed checks stay unverified.

For captures, inspect existing scenarios and plan the smallest discriminating run. Preserve current authorization scope; adapter installation, project execution, GPU use, hardware profiling, and publishing are separate actions where tooling/user requires them. Do not infer approval from a prior run or another project's permissions. Missing tools or permission limit evidence, not honest code review.

Deliver changed behavior, validation, measured budgets when available, and unresolved visual evidence. Do not expand implementation into software installation, asset sourcing, public uploads, or unrelated gameplay repairs.
