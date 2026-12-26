# Dynamic Crowd (RSMods External Mod)

Adds a reactive Guitar Hero / Rock Band-style concert crowd to Rocksmith 2014 via RSMods' post-mix Wwise audio hook, plus an optional Crowd Meter HUD.

Includes `CrowdPacks/` (`GH_Arena` and `GH_Club`) in this repo.

## Install

1. Clone or download this repo into `DLL/ExternalMods/DynamicCrowd` inside `RSMods` (or place `xinput1_3.dll` + `mods.manifest.json` from a release next to the game).
2. Build `RSMods.sln` (`Release | Win32`) if building from source, then regenerate `mods.manifest.json`:

    powershell DLL/Framework/Tests/BuildAndRun.ps1 -DumpManifest -ManifestPath mods.manifest.json
