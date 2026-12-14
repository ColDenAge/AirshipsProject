# Custom Content Template

## Install
Copy this folder to `%APPDATA%\AirshipsGame\mods\`. If you rename it, change `id` in info.json to match.

## Add a faction
1. Put your ship, building and landship designs in the matching folders.
2. Rename `ConstructionStrategy/faction.json.example` to `faction.json`.
3. Replace the design names with your file names (without `.json`).
Compare with the game's `data/ConstructionStrategy/strategies.json` in case fields have changed.

## Modify a vanilla module
1. In the game's install folder, open `data/ModuleType` and find the module.
2. Copy its WHOLE entry into a new `.json` file in `ModuleType/`, inside `[ ]`.
3. Keep the same `name`, then change the values you want.
An entry with the same name replaces the original, so partial entries will not work.
Other item types work the same way, using the same folder name as in `data/`.

## Before publishing
Replace logo.png (512x512, RGB).
