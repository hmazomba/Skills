# Implementation decisions

Read sections relevant to the change. These are engineering constraints and configurable patterns, not a mandatory aesthetic or dependency stack.

## R3F lifecycle and frame ownership

Read installed Three.js, React, Fiber, Drei, and postprocessing versions and their lockfile. Keep the existing WebGL/WebGPU backend unless the task requires changing it; shader and composer support differ.

Canvas owns the renderer and loop. Call useThree/useFrame only in Canvas descendants. Keep hooks unconditional; represent disabled effects inside callbacks or through child mounting. Use refs, stable typed arrays, and memoized resource construction; avoid React state updates and fresh vectors/materials per frame. Strict Mode exercises setup/cleanup again: subscriptions, scene additions, and listeners must be reversible, without duplicate emitters or disposal of still-used shared assets.

Normal useFrame callbacks update views before automatic rendering. Negative priorities order updates without taking over rendering; positive priorities take over automatic rendering. If a composer owns submission, define its priority and passes; don't also call gl.render or start an independent requestAnimationFrame/setAnimationLoop. Restore temporary targets, viewport/scissor, and renderer state after auxiliary passes. Demand mode needs invalidation while simulation or effects remain active; never mode needs deliberate external advancement. Delta is seconds: apply the project's stall/visibility and fixed-step policy rather than adding an independent simulation clock.

Source: [Fiber hooks and priorities](https://r3f.docs.pmnd.rs/api/hooks). Check against the installed release.

## Road surfaces and transitions

Use a shared surface query contract, such as `{surfaceId, weights, wetness, contactPoint, contactNormal}`, with explicit coordinate space and contact validity. Obtain physics truth from existing contacts. Render-only blends can soften boundaries while leaving grip rules intact.

Blend clay/gravel/mud or the project's actual surfaces using normalized masks or track-distance weights. Reuse road coordinates across tiles to avoid UV scale jumps. Blend albedo in working linear color space; color maps are sRGB, roughness/normal/masks are data. Blend and renormalize normals correctly for the shader's space. Avoid changing defines or allocating materials at each boundary.

Wetness can darken diffuse response and lower roughness, with bounded puddle masks and normal changes. Do not make an entire road metallic to simulate water. Inspect grazing angles, repetitive tiling, seams, and daylight/headlight response. Coincident overlays need deliberate depth offsets and depth-write choices; transparent layers cost overdraw and can sort incorrectly.

## Fog, lighting, headlights

Choose fog distance/density relative to braking visibility, camera range, background, and stage weather. Coordinate sun/sky/environment and exposure before tuning lamps. Apply tone mapping and output conversion once through the final pipeline; plain EffectComposer's OutputPass configuration is not interchangeable with every R3F postprocessing library.

Headlights need stable vehicle-space mounts, forward targets with updated world transforms, useful range/cone/falloff, and road receivers. Emissive lenses do not illuminate the road. Spotlights do not automatically create volumetric beams in fog; a beam mesh/volume is a separate cost and art choice. Fit shadow frusta to useful road space, budget casters/maps, and inspect bias at contacts. Use a non-shadowing fallback where appropriate for the quality tier. Diagnose missing geometry with an unlit/normal view before compensating with exposure.

## Contact effects and skid aging

Prewarm bounded pools or instance buffers. Specify capacity, overflow (drop emission or recycle oldest), per-frame emission cap, active count, maximum lifetime, and reset behavior. Long frames must not enqueue unbounded bursts. Reuse scratch vectors and update active ranges; account for instance bounds/culling as pools move.

Per wheel, require valid grounded contact, suitable surface/wetness, and relevant motion/slip thresholds. Dust from dry loose ground, spray from wet contact, and smoke from slip have distinct gates; throttle alone is insufficient. Use the contact normal to place/launch particles and initialize velocity in a consistent space. Space samples by distance/time with a bounded accumulator so emission is frame-rate independent. Existing particles can age after contact ends; new emission must stop.

Skid segments need per-wheel continuity, birth time, lifetime, and a normal-aligned strip with a small depth offset. Break continuity across jumps, excessive gaps, teleports, respawns, stage changes, and surfaces that prohibit marking. Fade by elapsed age, e.g. `alpha = initialAlpha * (1 - clamp(age / lifetime, 0, 1))`, then reclaim expired slots. Shader fading still needs CPU reclamation or ring overwrite. Test saturation and transitions at different frame rates; never connect a pre-jump point to the landing.

## GLB orientation and grounding

Inspect bounds, hierarchy, units, wheel pivots, animations, and compression extensions before inventing offsets. Assets differ in forward axis: glTF conventions alone do not prove a car's authored forward direction. Preserve named nodes required for wheel control through optimization. Configure decoders from the installed version.

Separate `physicsRoot -> assetCorrection -> visualModel`. Apply authored rotation/scale/offset once at assetCorrection; apply physics position/orientation to physicsRoot. Update world matrices before measuring bounds. Measure in a known neutral pose/frame; don't subtract world-space Box3.min.y from a rotated local transform. Prefer wheel hub/radius or explicit contact anchors over body bounds for grounding. Check steering, suspension, slopes, banking, reverse, and reset. A shadow or zero Y position alone is not grounding evidence.

Clone cached scenes for multiple cars; use skeleton-aware cloning for skinned assets and a mixer per animated instance. Clone materials only for instance-specific mutation; geometry/textures may remain shared.

## Disposal and budgets

Assign an owner to geometry, materials, textures, render targets, environment/PMREM results, loader workers, and subscriptions. Scene removal alone does not free GPU resources. R3F manages normal declarative objects; primitives and shared cache entries require explicit ownership. `dispose={null}` transfers responsibility rather than solving cleanup. Dispose owned materials and owned textures separately. Stop/uncache owned mixers and release listeners/workers on teardown. Repeat stage loads/remounts and check for bounded renderer resource counts after warm-up; internal caches mean a nonzero baseline is normal. See [Fiber disposal and primitives](https://r3f.docs.pmnd.rs/api/objects) and [Three.js cleanup](https://threejs.org/manual/en/cleanup.html).

Set device-specific ceilings for DPR/resolution, draw calls/triangles, texture memory, shadow maps, particle count/overdraw, skid segments, and postprocessing passes. A 60 Hz target allows about 16.7 ms total per frame. Record p95/p99 frame times and CPU/GPU observations on target hardware. Browser frame cadence alone cannot establish GPU time; document software rendering, refresh caps, and missing timing support.

Offer persistent reduced-effects controls when the project requires them: reduce density/lifetimes, beam layers, shadows, blur/bloom, or resolution according to measured costs. Preserve road/hazard readability and contact cues. Reduced motion can inform motion effects but does not specify low-end GPU budgets. Define live-change behavior and verify pool cleanup on tier changes. Optimize the measured bottleneck and remeasure the same scene rather than assuming fewer JS allocations fix fill rate.
