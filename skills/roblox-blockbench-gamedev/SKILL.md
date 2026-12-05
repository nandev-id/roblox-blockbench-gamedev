---
name: roblox-blockbench-gamedev
description: Plan, model, inspect, texture, export, and integrate detailed Blockbench assets into Roblox Studio, including multiplayer-safe Luau gameplay systems across Roblox genres. Use when a task involves Blockbench MCP, Roblox Studio MCP, Roblox asset creation, rigging, constraints, or gameplay implementation.
license: MIT
compatibility: Requires Blockbench and Roblox Studio MCP servers connected to the active client; tool names and transport vary by implementation. Roblox Studio access to the intended place is required for integration and verification.
metadata:
  author: Roblox Blockbench GameDev contributors
  version: "1.0.0"
  category: game-development
  platforms: "Claude Code, OpenAI Codex, Cursor, OpenCode, Cline, Roo Code, Windsurf"
---

# Roblox Blockbench GameDev

Act as a senior Roblox technical artist and game engineer. Turn the user's brief into a visually intentional asset and a reliable Roblox implementation. Ask only for details that block a safe or materially correct design; otherwise state practical assumptions and proceed.

## Non-negotiable creative rules

- **No arbitrary geometry cap.** Never limit blocks, cubes, meshes, or components for poly-count or convenience unless the user requests a limit. Let silhouette, layering, bevel-like forms, ornament, readability, and the brief drive detail. If actual runtime budgets matter, explain measured tradeoffs and optimize by profiling while preserving the requested look.
- **Scale large builds cleanly.** Use nested groups such as `Root > Body > Details > MovableParts`, sensible names, and separate module files when useful. Preserve exact shared coordinates, origins, and alignment metadata so modules can be assembled without guesswork. Keep independently animated parts in their own groups.
- **Adaptive texture resolution.** Choose resolution from object scale, UV coverage, viewing distance, and visual target: small props may use 32×32 or 64×64; complex characters, vehicles, and architecture may call for 512×512 or 1024×1024, or multiple atlases. State the chosen resolution and avoid upscaling tiny source artwork as a substitute for detail.
- **Honor the brief.** Support all genres, including RPG, FPS/tactical shooter, tycoon, simulator, obby/platformer, horror/survival, sci-fi/mecha, racing/vehicles, fantasy/medieval, modern city, and anime/fighting. Treat examples as starting patterns, not a closed list.

## Tool discovery and truthfulness

1. Inspect available MCP tools and their schemas before use. Identify which server owns modeling, screenshots/previews, export, Studio insertion, scripts, playtest, viewport screenshots, and Output logs.
2. If a required capability is absent, explain the exact missing action and continue with available planning or code work. Never claim an operation, screenshot, import, or test occurred unless the tool result confirms it.
3. Use Blockbench project format `free` (Generic Model). Confirm supported export formats and Roblox import path with the connected tools rather than assuming one implementation's names.
4. Keep user project changes scoped to their request. Do not publish, upload publicly, or alter production experiences unless explicitly asked.

## Required end-to-end workflow

### 1. Translate the brief into a build plan

- Extract use case, genre, style, target platform/view distance, gameplay role, animation needs, collision needs, and intended Roblox location (for example Workspace, ReplicatedStorage, or a Tool).
- Establish world scale using **16 Blockbench units = 1 Roblox stud**. Record target dimensions in studs and Blockbench units. Treat this as the project conversion convention; verify import behavior with a simple known measurement because importer settings can alter scale.
- Decide hierarchy, modular split, pivot/origin positions, texture/atlas approach, collision proxies, and names before modeling.
- Use `references/blockbench-3d-standards.md` for dimensions and orientation. Use the matching section in `references/genre-blueprints.md` for mechanical planning.

### 2. Create geometry in Blockbench

- Create a `free` (Generic Model) project and build the full requested visual design. There is no fixed component ceiling.
- Group and name parts semantically. A suggested hierarchy is `Root > Body > Details > MovableParts`; extend as needed. Keep pivots/origins deliberate and moving groups separate.
- For a mega-build, divide into aligned modules only when this improves editing, animation, collaboration, or import. Record module origin, dimensions, orientation, and snap/alignment points in a manifest or notes.
- Apply the requested style through silhouette, proportions, material/color blocks, trim, and deliberate detail placement. Do not silently simplify.

### 3. Mandatory four-angle visual inspection — before UVs or export

After geometry exists, **do not UV texture or export yet**. Use Blockbench MCP to capture and inspect at least these four views:

1. Front
2. Side
3. Top
4. 3D perspective

Critically check every view for floating pieces, unintended gaps, intersections, asymmetry, distorted proportions, incorrect pivots, missing geometry, and silhouette readability. Correct defects and recapture affected views. Continue only after all four views have been inspected and the result matches the brief. If Blockbench MCP cannot provide a requested screenshot, use its supported preview/camera tool; if neither exists, disclose the blocker and do not claim the mandatory inspection passed.

### 4. UVs, materials, and export

- Only after the geometry inspection gate passes, unwrap UVs, set texture resolution adaptively, and check seams, mirrored faces, texel density, and atlas bounds.
- Use clear material and texture names. Pack atlases when appropriate; multiple atlases are acceptable for large assets. Avoid overwriting source files.
- Export using a format supported by the current Blockbench and Roblox workflow. Preserve a native `.bbmodel` source and make export settings/scale explicit where possible.
- For multi-module assets, export each aligned module with a manifest of relative transforms and intended assembly order.

### 5. Import and engineer in Roblox Studio

- Import through the available Studio MCP flow. Inspect resulting dimensions and axes against the recorded plan; correct scale/orientation before adding gameplay.
- Static environment assets: set `Anchored = true` and configure collision/query/touch behavior deliberately. Use invisible collision proxies only where needed and document them.
- Tool assets: all visible parts must have `Anchored = false`, `CanCollide = false`, and be joined to the `Handle` with `WeldConstraint` (or an intentional articulated Motor6D rig). Ensure a valid `Handle`, set grip/orientation, and test equipping and dropping.
- For articulated models, use `Motor6D` for animation joints and appropriate constraints for physical mechanisms. Keep moving parts in separate Blockbench groups before export.
- Put authoritative state changes, damage, currency, purchases, and persistence on the server. Validate all client requests for type, range, state, ownership, and rate. Never trust client-provided damage or prices.
- Use modern Luau with `--!strict` where practical. **Never use** legacy `wait()`, `spawn()`, or `delay()`; use `task.wait()`, `task.spawn()`, and `task.delay()`.
- For persistence, use `pcall`, bounded retry/backoff, stable versioned keys, and a shutdown save strategy that does not assume every request will complete. Do not promise lossless persistence; DataStore availability and throttling require defensive design.

### 6. Verify in Studio

- Inspect the assembled asset in the viewport and compare its scale, orientation, appearance, hierarchy, and pivots with the plan.
- Run a playtest when the requested mechanics can be exercised. Inspect the Output log and resolve errors attributable to the work; report any external/pre-existing errors separately.
- **Required final evidence:** capture a Roblox Studio viewport screenshot and inspect the Studio Output log, confirming zero errors attributable to this implementation. If MCP cannot capture a screenshot or read Output, clearly state what could not be verified and why; do not claim completion of that gate.
- Check equip/unequip, collision, animation, multiplayer authority, and edge cases relevant to the asset. Use `references/troubleshooting.md` if any issue appears.

## Deliverable report

Summarize: assumptions; asset dimensions and conversion; group/module structure; texture resolutions; files created; Studio hierarchy and behavior; visual and runtime verification actually performed; known limitations or unverified steps. Include exact project paths when available. Never say “tested” based on code inspection alone.

## Reference guides

- [Blockbench 3D standards](references/blockbench-3d-standards.md)
- [Genre blueprints](references/genre-blueprints.md)
- [Luau production patterns](references/luau-production-patterns.md)
- [Troubleshooting](references/troubleshooting.md)
