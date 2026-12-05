# Blockbench 3D Standards for Roblox

This guide defines a consistent authoring convention. Check importer settings in the current toolchain; importers can override scale, axes, pivots, or texture support.

## Scale convention

**16 Blockbench units = 1 Roblox stud.** Therefore `Blockbench units = studs × 16` and `studs = Blockbench units ÷ 16`. Example: a 4-stud door is 64 Blockbench units high. Keep the native model and export settings consistent, then verify with a known-size calibration part in Studio before building the rest of a project.

## Suggested dimensions

Dimensions are approximate bounding dimensions in studs (X × Y × Z), suitable as starting points. Fit gameplay, avatar proportions, camera, and the intended art style.

| Asset | Suggested size | Notes |
|---|---:|---|
| R15 avatar | 4 × 5.5 × 2 | Typical standing envelope; character scale and body package vary. |
| R6 avatar | 2 × 5 × 1 | Classic block silhouette; accessories extend the envelope. |
| One-hand melee weapon | 0.25 × 2.5 × 0.25 | Blade length roughly 2–3 studs; set grip separately. |
| Two-hand melee weapon | 0.4 × 4 × 0.4 | Keep the handle and hand spacing readable. |
| Pistol | 0.35 × 0.8 × 1.3 | Orientation depends on grip convention; include muzzle and grip markers. |
| Rifle | 0.35 × 1.2 × 3.2 | Receiver, barrel, scope, stock, magazine, muzzle, and grip can be modular. |
| Compact ground vehicle | 5 × 2 × 8 | Chassis only; wheel envelope may increase dimensions. |
| Large vehicle | 8 × 3 × 14 | Tune to seating and road width. |
| Small aircraft | 8 × 2 × 10 | Wingspan × body height × length; define center of mass. |
| Large aircraft | 18 × 5 × 22 | Include clearance for wings and moving surfaces. |
| Interior door | 3.5 × 7 × 0.3 | Opening/frame should exceed character envelope with clearance. |
| Gate | 8 × 8 × 0.5 | Split leaves into pivoted moving groups if animated. |
| Single floor | 24 × 12 × 24 | Floor-to-floor height varies by style and gameplay. |
| Small tree | 4 × 8 × 4 | Crown envelope; trunk and canopy may need separate collision. |
| Large tree | 10 × 20 × 10 | Use multiple foliage layers for silhouette and depth. |

## Axis and facing

- Project convention: **`-Z` is forward**. Roblox `LookVector` points along the negative local Z axis of a CFrame, so a model authored facing `-Z` aligns naturally when its pivot CFrame is used as its forward frame.
- `+Y` is up; use `X` for lateral width. Verify the imported model's pivot/orientation in Studio because an export conversion may rotate axes.
- Add named markers or attachments such as `Muzzle`, `Grip`, `Seat`, `Wheel_FL`, or `Hinge` where gameplay needs precise placement. A marker is metadata/geometry placement, not a guarantee the exporter creates Roblox Attachments automatically.

## Origins and pivots

| Object | Origin/pivot placement |
|---|---|
| Static prop/building | At ground contact, centered in footprint where practical; simplifies placement and snapping. |
| Character | At ground/root center aligned to HumanoidRootPart convention; keep limbs' pivots at anatomical joints. |
| Sword/staff | At grip center or handle base, oriented for the intended hand pose. |
| Firearm/tool | At grip/Handle reference; muzzle marker at barrel exit. Validate Roblox Tool grip after import. |
| Door | On hinge axis at the hinge edge, at the intended vertical rotation center. |
| Chest lid | Along rear hinge axis; separate lid group from base. |
| Wheel | Exact center of axle; local axle axis must match the constraint/rotation axis. |
| Propeller | Center of shaft; local spin axis aligned with shaft. |
| Vehicle | Near chassis center of mass at ground-relative ride height; wheel pivots centered on each axle. |
| Modular building section | At a documented corner or grid origin shared by all modules. Record offsets exactly. |

## Grouping and rigging

- Use semantic, stable names. Suggested hierarchy: `Root > Body > Details > MovableParts`; add groups for collision proxies, decoration, or modules where helpful.
- Every independently moving object gets its own group and intentional pivot before export. Examples: doors, lids, wheels, turrets, blades, limbs, elevator platforms.
- For articulated characters/mecha, group by bone/joint and avoid putting static decorations under a moving joint unless intended. Check joint orientation and range of motion.
- In Roblox, map the intended joints to `Motor6D` for animation or `HingeConstraint`, `CylindricalConstraint`, and other constraints for physical mechanisms. Imported groups do not automatically become correctly configured joints; inspect and assemble explicitly.
- For a large build, split modules along sensible seams. Store each module's origin, dimensions, intended pivot, orientation, and assembly offset. Confirm that reassembly reproduces the complete silhouette without gaps.

## Texture and UV checks

Choose texture sizes by visible surface area, viewing distance, style, and platform budget. Small props often fit 32×32 or 64×64; mid-size assets may need 128×128 or 256×256; complex characters, vehicles, and architecture can need 512×512 or 1024×1024, possibly multiple atlases. These are useful ranges, not caps. Keep UV islands inside the intended atlas, inspect seams and mirrored faces, and maintain readable texel density.

## Four-view inspection checklist

Before UV work or export, capture and inspect Front, Side, Top, and 3D Perspective views in Blockbench. Check:

- Silhouette, proportions, alignment, and missing elements.
- Floating pieces, accidental gaps, z-fighting, and unintended intersections.
- Pivot/origin placement and the swept space of moving parts.
- Left/right symmetry where intended and asymmetry where specified.
- Module seams and attachment points.
- Readability at the expected in-game camera distance.

Fix defects and recapture views before proceeding. After import, inspect Studio viewport and Output log as a separate gate.
