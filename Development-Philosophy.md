[[Home]] > [[Development Philosophy]]

# Development Philosophy

This page outlines the core architectural and design rules that govern the development of **Terraframe**. These rules ensure the game remains modifiable, scalable, and friendly to future multiplayer integration.

## 1. Data-Driven Architecture (No Hardcoding)
*   **The Rule:** Game balance, recipes, stats, drop tables, and spawn rules must never be hardcoded into GDScript logic.
*   **Authoring:** All variable data is authored as Godot **Custom Resources** (`.tres`), giving typed, inspector-editable definitions for development.
*   **Mod Overrides:** An optional JSON override layer is read from a `mods/` folder at startup and patches loaded resource values, so balance mods require no engine access.

## 2. Player Customization & World Settings
*   **Global Profiles:** The game includes developer-balanced global presets (e.g., "Creative", "Normal", "Hard"). 
*   **Per-World Generation:** When creating a New World, a menu pops up (similar to *Necesse*) pre-loading the default "Normal" profile. Players can tweak any slider from this baseline for their specific world.
*   **In-Game Toggling:** Settings that do not affect world generation (e.g., combat balance, drop rates, death penalties) can be edited mid-game via the settings menu. World generation settings (e.g., resource density, biome layout) are locked after creation.

## 3. Modding
*   Balance and content mods are supported through the data layer described above. Modders edit values and add entries via JSON overrides (or Custom Resources if they use Godot), without modifying core scripts.

## 4. Multiplayer-Ready Foundation
*   **Terraframe** is designed and balanced as a single-player experience first, but all balance and mechanics are designed with multiplayer in mind, and the game is intended to ship with multiplayer.
*   Simulation logic is kept separable from presentation where practical, and per-entity systems (threat, loot, companion ownership) are designed so they can scale to multiple players. Detailed multiplayer design is deferred to a later page.