# Genre Blueprints

Use these blueprints to translate a game concept into assets and mechanics. Adapt dimensions, style, networking, and complexity to the brief. There is no preset geometry count limit.

## FPS / tactical shooter

**Asset plan:** author a first-person viewmodel and (if needed) a separate world model; group `Receiver`, `Barrel`, `Scope`, `Magazine`, `Stock`, `MuzzleDevice`, and `Grip`. Put `Muzzle` at the barrel exit and grip/aim markers where hands and camera should align. Keep animations and recoil pivots intentional. Match viewmodel proportions to the camera rather than blindly reusing a world-scale asset.

**Gameplay:** server validates fire cadence, equipped weapon, ammo, origin proximity to the character, aim direction sanity, and target/range. For hitscan, raycast on the server or validate client aim and perform authoritative raycasts server-side. For projectiles, spawn and simulate authoritative projectiles on the server where feasible. Never accept client-reported hits or damage as truth. Add line-of-sight and team checks.

## RPG / fantasy

**Asset plan:** layered swords/staves, readable grip, emissive or particle attachment markers, modular armor, dungeon props, and hinged treasure chests with a lid pivot at the rear hinge. Use collision proxies for intricate props if needed.

**Gameplay:** inventory and item ownership are server-authoritative. Validate item IDs against server catalogs. Combat uses server-side range checks and hitboxes, cooldowns, state checks, and damage rules. Chest opening uses a `ProximityPrompt` with server-side access/loot checks and a `TweenService` animation; avoid granting rewards from client-only UI.

## Vehicles / racing

**Asset plan:** separate chassis, four wheel groups, steering components, suspension/axle details, and optional moving aero surfaces. Put each wheel pivot exactly at axle center and document the local spin axis. Keep visual wheels separate from collision/constraint parts where appropriate.

**Gameplay:** use `VehicleSeat` as an input source and assemble with `HingeConstraint` for wheel rotation, `CylindricalConstraint` for suitable suspension, and attachments aligned to axes. Choose network ownership intentionally, validate speed/telemetry on the server, and avoid trusting client position for rewards or checkpoints. Test collisions, suspension travel, and seat exit.

## Tycoon / simulator

**Asset plan:** build machine stages as named modules: conveyor, dropper, upgrader, collector. Moving belts, arms, and outlets get dedicated pivots. Make purchase pads and interaction markers easy to identify and align to a tycoon grid.

**Gameplay:** the server checks ownership, unlock order, price, and currency before purchases. Currency updates and production are authoritative. Persist versioned player data with `DataStoreService`, `pcall`, bounded retry/backoff, schema validation, and safe shutdown handling. Use idempotent purchase logic to avoid duplicate grants. See Luau patterns.

## Horror / survival

**Asset plan:** use silhouette, broken trim, layered grime, restrained light sources, and environmental storytelling. Build doors with a pivot at the hinge and frames as static groups. Separate flickering lights, vents, props, and hazards for runtime control.

**Gameplay:** interact through `ProximityPrompt`, but validate distance, state, and permissions on the server. Tween doors and scripted props with cancellation/state handling. Keep survival resources and damage authoritative. Use audio/lighting for atmosphere without using client-only effects to gate gameplay.

## Obby / platformer

**Asset plan:** modular platform families, clear color/material language, hazards, moving platforms with pivots at their motion origin, and checkpoints visually distinct from hazards. Design edges for camera readability and character clearance.

**Gameplay:** moving hazards use server-owned state or deterministic shared timing as appropriate. Checkpoints are set after server validation of touch, character identity, and progression. On respawn, restore only a checkpoint the server recorded. Debounce touch events and handle character removal.

## Sci-fi / mecha

**Asset plan:** organize `Root > Torso > Details > MovableParts` plus independent arms, legs, cockpit, thrusters, and weapon modules. Use nested groups and aligned files for mega-builds. Put pivots at shoulders, hips, elbows, knees, turrets, and rotor axes. Detail the silhouette freely; select one or more atlases to fit the visual target.

**Gameplay:** represent articulated motion with `Motor6D` or suitable constraints, define joint limits and animation ownership, and validate weapon actions on the server. Keep collision proxies simple enough for gameplay while preserving the full visual geometry.

## Modern city / architecture

**Asset plan:** create grid-aligned wall, window, floor, roof, trim, sign, and facade modules with documented origins and offsets. Use texture atlases or repeated materials intentionally. Preserve facade detail; build interiors and collision proxies according to traversal needs.

**Gameplay:** use anchored static geometry; doors/elevators get separate moving groups. Stream or organize large districts in manageable sections where the experience architecture supports it. Verify seams and scale against avatars in Studio.

## Anime / fighting

**Asset plan:** use expressive silhouettes, readable accent colors, modular gauntlets/weapons, and a clear arena boundary. Place hitbox reference points and animation pivots deliberately. Keep cosmetic VFX distinct from collision-critical shapes.

**Gameplay:** server validates move ID, cooldown, state, range, facing, and target eligibility. Use server-controlled hitboxes or server-validated attack windows. Apply damage once per target per activation, and avoid trusting client hit claims.

## General integration checklist

1. Confirm scale and `-Z` forward convention.
2. Complete the four-view Blockbench inspection before UVs/export.
3. Preserve separate groups for every moving part.
4. Import, inspect, and set anchoring/collision intentionally.
5. Keep gameplay authority on the server and validate remotes.
6. Capture the Studio viewport and inspect Output for implementation errors.
