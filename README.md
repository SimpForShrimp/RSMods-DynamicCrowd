# Dynamic Crowd (RSMods External Mod)

Adds a reactive Guitar Hero / Rock Band-style concert crowd to Rocksmith 2014 via RSMods' post-mix Wwise audio hook, plus an optional Guitar Hero (arched) or Rock Band (vertical) Crowd Meter HUD (off by default).

## Building

Clone this repo into `DLL/ExternalMods/DynamicCrowd` inside your `RSMods` repository and build `RSMods.sln` (`Release | Win32`):

    git clone https://github.com/SimpForShrimp/RSMods-DynamicCrowd.git DLL/ExternalMods/DynamicCrowd

Then regenerate your custom `mods.manifest.json` and place it next to `RSMods.exe`:

    powershell DLL/Framework/Tests/BuildAndRun.ps1 -DumpManifest -ManifestPath mods.manifest.json

## Audio Packs

The `GH_Arena` and `GH_Club` 16-bit PCM WAV packs are included under `CrowdPacks/` and loaded automatically by the mod (no manual copying required):

- `beds/` - `0_intro.wav`, `1_danger.wav`, `2_poor.wav`, `3_norm.wav`, `4_good.wav`
- `transitions/` - `to_bad/`, `to_good/`, `recover/`, `cool_down/`
- `stingers/` - `boo_burst/`, `heckle/`, `gasp/`, `cheer_burst/`, `solo_scream/`, `outro_win/`, `outro_boo/`
