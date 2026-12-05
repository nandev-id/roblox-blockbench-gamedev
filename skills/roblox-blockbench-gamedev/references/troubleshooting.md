# Troubleshooting

Diagnose from measurements and tool output. Correct one class of error at a time and verify again in both Blockbench and Studio where applicable.

## Model imports too small or too large

1. Check the asset's known Blockbench dimensions and convert with `16 units = 1 stud` (divide Blockbench units by 16).
2. Inspect Blockbench export scale and Roblox import settings for an extra conversion factor or unit setting.
3. Import a simple calibration part with known dimensions and compare its Studio `Size`/bounding box.
4. Correct the export/import scale once, then verify representative assets; avoid stacking compensating scale changes on both sides.
5. Recheck Tool grip and constraint attachments after any scale correction.

## Texture missing, incorrect, or blurry

1. Confirm the export format supports the texture workflow and that texture/image files were included or uploaded as required.
2. Check UV islands are inside the atlas bounds and use the intended texture/material names.
3. Inspect importer messages and asset permissions/availability. Verify the uploaded image is the expected one.
4. If blurry, inspect source resolution, UV texel density, compression, mipmapping, and in-game viewing distance. Increase resolution only when the asset needs it; multiple atlases may be appropriate.
5. Re-open the native Blockbench file to confirm the texture was saved and linked.

## Model faces backward or rotates 180 degrees

1. Confirm the project convention: forward is `-Z`, up is `+Y`; Roblox `LookVector` is local `-Z`.
2. Compare a named forward marker in Blockbench and Studio. Inspect the imported pivot orientation and importer axis conversion.
3. Rotate the root/model pivot or export orientation once, rather than rotating every child part.
4. Verify front, side, and perspective views in Studio and retest attachments, muzzle, and seating alignment.

## Tool parts fall apart on equip

1. Confirm a BasePart named exactly `Handle` is a direct or discoverable child of the Tool and the parts are positioned correctly before welding.
2. Ensure every visible BasePart is `Anchored = false`, `CanCollide = false`, and welded to Handle with a valid `WeldConstraint` (or intentionally attached via Motor6D).
3. Check for duplicate/contradictory constraints and parts accidentally left outside the Tool hierarchy.
4. Test equip, movement, unequip, and drop in Studio. Adjust `Tool.Grip` or attachment placement after the physical assembly is stable.

## Blockbench MCP endpoint does not respond

1. Verify Blockbench is running and the MCP integration/plugin is enabled.
2. Confirm the configured endpoint and transport match the server's actual documentation; the example uses `http://localhost:3000/bb-mcp` only as a placeholder convention.
3. Check the local port is listening, the URL path is exact, and the MCP client has completed initialization.
4. Review Blockbench and MCP server logs for bind errors, unsupported transport, or version mismatch.
5. Restart the MCP server and reconnect the client if needed. Do not expose an unauthenticated local development endpoint to a public network.

## Geometry has gaps or floating pieces

Revisit the required Front, Side, Top, and 3D Perspective inspection. Check object transforms, group pivots, hidden faces, module origin manifests, and coordinate rounding. Fix in Blockbench, recapture affected views, and only then export again.

## Roblox Studio reports script/runtime errors

Read the exact Output message and stack location, check object names/types and script execution context, then reproduce with the smallest relevant setup. Confirm server/client placement, RemoteEvent arguments, and cleanup on removal. Fix errors caused by the implementation and rerun the relevant playtest; distinguish unrelated existing errors in the final report.

## Moving part pivots incorrectly

Check the Blockbench group's origin before export and the Roblox model pivot after import. For a door/lid, the pivot must lie on the hinge axis; wheel pivots belong at axle centers. For a Motor6D or constraint, align attachment/joint axes in Studio and confirm the intended range of motion in a small test before duplicating the assembly.
