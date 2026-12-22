# Wormhole Logistics (SubspaceTransport)

BepInEx 5 plugin for Dyson Sphere Program, in C#. Players read `README.md`; design decisions live in `REQUIREMENTS.md`.

## Building and checking

- The project only builds against a local game install. Set `DSP_GAME_DIR` (and `DSP_BEPINEX_DIR` / `DSP_LDBTOOL_DIR` if BepInEx or LDBTool live elsewhere) and run `dotnet build SubspaceTransport.csproj -c Release`. Without them the `ValidateGameReferences` target fails on purpose.
- Cloud sessions have no game files and no `dotnet`, and the mod can only be exercised inside the game. So there is no test or check script. Say what was and wasn't verified (usually "read, not built or run") rather than implying it was run.
- `scripts/package.sh` builds the Thunderstore zip into `dist/` (git-ignored).

## Things the code doesn't tell you

- Stay on C# 7.3 and `net472`. The game runs on Unity's Mono, and newer syntax will not compile against this project's `LangVersion`.
- The version string is in three places and they must match: `PluginVersion` in `Plugin.cs`, `version_number` in `manifest.json`, and `version` in `scripts/package.sh`.
- Never renumber or remove a tech, item, recipe or model ID. Saved games refer to them. The pre-0.7.0 depot restocker (model 680) is still registered only so old saves load. New IDs must stay clear of More Megastructures, which uses models 352-357 and 552-562; the ones this mod uses are the `*Id` constants in the `*Content.cs` and `*Technology.cs` files.
- More Megastructures is an optional soft dependency. Keep all references to it in `MoreMegaStructureCompat.cs` (plus the existing hook in `BatterySphereEditorUI.cs`) so the mod still loads without it.
- Anything a player can see or must save changes behaviour in both `README.md` (what it does, as shipped in the package) and `REQUIREMENTS.md` (dated decisions). Update both with the code.
