# Roblox Blockbench GameDev

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-4c8bf5)](https://agentskills.io/) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Roblox](https://img.shields.io/badge/Roblox-Luau-00A2FF)](https://create.roblox.com/docs)

A production-minded Agent Skill that guides an AI to act as a senior Roblox technical artist and game engineer. It plans and builds detailed 3D assets in Blockbench, inspects them visually, and integrates them into Roblox Studio with maintainable Luau gameplay systems.

## Architecture

```text
Player brief
   └─ Skill workflow and genre blueprint
       ├─ Blockbench MCP: plan → model → inspect four views → UV/materials → export
       └─ Roblox Studio MCP: import → assemble → physics/rigging → Luau → verify
```

The skill adapts detail and texture resolution to the asset. It does not impose an arbitrary block, cube, mesh, or component ceiling. Large builds use clean nested groups or accurately aligned modules so they remain editable and assemblable.

## Genre coverage

FPS and tactical shooters, RPG and fantasy, tycoon, simulator, obby and platformer, horror and survival, sci-fi and mecha, racing and vehicles, medieval, modern city, anime and fighting, and other Roblox genres. See [genre blueprints](skills/roblox-blockbench-gamedev/references/genre-blueprints.md).

## Requirements

- Node.js and `npx` for the skills CLI.
- Roblox Studio with the Roblox Studio MCP server connected and permitted to inspect/edit the intended place.
- Blockbench with the Blockbench MCP server running and connected. The example endpoint is `http://localhost:3000/bb-mcp`; adapt it to the server's actual transport and configuration schema.
- A Roblox test place and permission to import assets and run playtests.

MCP server setup and tool names vary by implementation. Use the server maintainers' current installation instructions and expose only trusted local services.

## Install

From a client that supports the Agent Skills ecosystem:

```bash
npx skills add nandev-id/roblox-blockbench-gamedev
```

Replace `<owner>` with the GitHub account or organization that hosts this repository. The CLI detects supported clients; select Claude Code, OpenAI Codex, Cursor, OpenCode, Cline, Roo Code, or Windsurf when prompted if needed. To install from a local checkout, run `npx skills add ./path/to/roblox-blockbench-gamedev`.

### Manual installation

Copy the `skills/roblox-blockbench-gamedev` directory into the skills directory recognized by your client. Common project-level locations include `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.opencode/skills/`, `.cline/skills/`, `.roo/skills/`, and `.windsurf/skills/`. For Codex, use the configured skills directory (commonly `$CODEX_HOME/skills/` or `~/.agents/skills/`). Client conventions evolve; consult the client's Agent Skills documentation and ensure the `SKILL.md` stays inside the named skill directory.

### MCP configuration

`examples/mcp.json` shows a portable example of configuring both MCP servers. MCP client config formats differ; merge the server entries into the configuration file documented by the chosen client. Do not paste secrets into a committed config file.

## Example prompts

1. **FPS:** “Create a detailed modular sci-fi rifle with receiver, barrel, scope, magazine, muzzle and grip points. Inspect four angles before export, then import it and make a server-validated hitscan Tool.”
2. **RPG:** “Build an ornate fantasy sword and hinged treasure chest for a Roblox RPG. Add a clean hierarchy, inspect all required views, then make the chest open with a prompt and tween.”
3. **Vehicles:** “Model a rally car with separate wheel groups and axle-centered pivots. Import it and assemble a safe VehicleSeat prototype with server-owned constraints.”
4. **Tycoon:** “Create a detailed conveyor dropper and upgrader set. Integrate a server-authoritative purchase flow and persistent currency with safe DataStore handling.”
5. **Horror:** “Build a decayed asylum door, frame, hinges and layered grime. Add an atmospheric interaction sequence and verify collision and lighting in Studio.”
6. **Obby:** “Design a colorful moving platform set with distinct parts and pivots. Add checkpoint respawning and a server-controlled timed hazard.”
7. **Mecha:** “Make a highly detailed transformable mecha with nested body, arm, leg and movable-part groups. Preserve module alignment and set up articulated Motor6Ds.”
8. **Modern city:** “Create a modular multi-story storefront facade with signs, windows, trim and a consistent grid. Choose texture resolution from the final UV needs.”
9. **Anime fighting:** “Model a stylized arena and modular gauntlets. Add a server-validated melee hitbox with range, cooldown and type checks.”

## Repository map

- `skills/roblox-blockbench-gamedev/SKILL.md` — required operating procedure and safety/quality gates.
- `skills/roblox-blockbench-gamedev/references/` — dimensions, genre recipes, Luau patterns and troubleshooting.
- `examples/mcp.json` — illustrative dual-server setup.

## Contributing

Submit focused changes with clear reproduction steps for tool-specific behavior. Keep examples safe for multiplayer, document assumptions, and avoid hard-coded secrets or claims that depend on one MCP implementation.

## License

MIT. See [LICENSE](LICENSE).
