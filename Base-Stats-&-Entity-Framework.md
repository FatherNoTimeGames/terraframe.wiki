[[Home]] > [[Base Stats & Entity Framework]]

# Base Stats & Entity Framework

This page defines the core mathematical language shared by the Player, the Companion Mech, and the Feral Mechs. By using a unified stat system, the game ensures consistent interactions, predictable scaling, and seamless transitions when piloting the Companion.

## 1. The Four Core Stats
Every entity in the game (Player, Companion, Enemies) shares the same four base stats.

*   **Vitality:** Governs Max HP, Inventory Carry Capacity (player), Cargo Capacity (companion), and Equipped Weight Class thresholds.
*   **Agility:** Governs base movement speed, dodge animation speed (recovery time), and attack speed. *(Note: Agility does NOT govern i-frames. i-frames are tied to Weight Class).*
*   **Strength:** Governs raw melee damage, physical stagger potential (Poise Damage), and armor-breaking power. Heavy ranged weapons also have flat Strength requirements to equip ("Draw Weight").
*   **Utility:** Governs C.A.S.T. scan speed, salvage speed and yield, crafting speed, and repair efficiency. Because incoming hits cancel scans, Utility is the primary stat for safe, tactical scanning.

## 2. Damage Mitigation (No Defense Stat)
There is no "Defense" base stat. Damage mitigation is tied entirely to the **Armor Rating** of equipped gear and mech plating. Vitality simply provides a larger raw HP pool to absorb the mitigated damage. This ensures that crafting and looting new armor sets feels directly impactful to survival.

## 3. The Math Model (Hardware vs. Software)
To prevent spreadsheet fatigue, stats are calculated using a standard Action-RPG formula: `(Base Integers + Gear Flat Integers) * (1 + Percentage Buffs)`.
*   **Base Stats (Integers):** Gained via level-up point allocation.
*   **Gear & Parts (Flat Integers):** Armor and Mech parts provide flat integer additions to specific stats (e.g., Iron Chestplate = +15 Vitality).
*   **Food, Mods & Abilities (Percentages):** Temporary buffs and utility mods provide percentage multipliers (e.g., "Nutrient Paste = +10% Max HP").

## 4. Stat Overrides (Piloting the Mech)
When the player mounts and pilots the Companion Mech, the controls remain identical to on-foot gameplay, but the **Mech's stats completely override the Player's stats** for the duration of the pilot session. The player's base stats are temporarily suppressed.

## 5. Companion Progression: Chassis vs. Core
The Companion's stats are derived from two distinct sources, perfectly matching visual intuition and the game's crafting loop:

*   **The Chassis (The Body / Base Stats):** The physical legs, torso, and arms provide the *Flat Base Integer Stats* and determine the mech's physical role and weight class. The companion's base stats do not increase via traditional XP; they increase when the player crafts and equips a higher-tier Chassis (e.g., upgrading from a Scrap-Wolf to a Steel-Wolf).
*   **The Core (The Brain / Gear & Multipliers):** The Archivist Orb acts as the companion's "skill tree." The player allocates Core Points into **Software Upgrades**, which provide percentage multipliers (e.g., +10% Attack Speed, +15% Carry Capacity) and unlock active abilities (Taunt, Repair Nanites).

## 6. Poise & The Interruption System
There is no separate "Posture Bar." Stagger is handled via a hidden Poise comparison, functioning as an interruption mechanic.
*   **Poise Damage:** Every attack generates Poise Damage, scaled by the weapon's weight and the attacker's Strength.
*   **Poise Threshold:** Every entity has a Poise value. If `Incoming Poise Damage > Defender's Poise`, the defender's current animation is canceled, and they are locked into a ~0.5s stagger/recovery animation.
*   **Weight Class i-frames (The Inversion):** Dodging relies on i-frames (invincibility frames) tied to equipped weight, not Agility:
    *   *Light Load:* Furthest dodge distance, but the **shortest** i-frame window. Relies on physically outrunning the attack via positioning.
    *   *Medium Load:* Average dodge distance, moderate i-frame window.
    *   *Heavy Load:* Shortest dodge distance (a quick side-step or armored brace), but the **longest** i-frame window. Relies on precise timing to turn armored mass into the attack and absorb it invincibly.
*   **No Free Hyper-Armor:** No weight class grants hyper-armor outside of its dodge i-frames. Hyper-armor and stagger immunity come only from limited defensive tech and abilities with a short active duration and a long cooldown (the "oh shit button"), per [[The Player & Survival]].

## 7. Unified Progression & XP
The player and the companion share a single "Engineer Level" and XP bar, preventing the companion from out-leveling the player and simplifying the UI.

*   **XP Sources:**
    *   *Scanning:* Large XP burst and blueprint unlocks (see the 1/5 mechanic below).
    *   *Defeating/Salvaging:* Standard XP scaled to the enemy's tier.
    *   *Crafting:* Small XP trickle (rewards factory usage).
    *   *Base Building:* **Zero XP** (prevents macro-grinding via wall placement).
*   **The 1/5 Scan Mechanic:** Every species has a set of up to 5 unique blueprints (e.g., Head, Chassis, Legs, Arms, Float/Tail/Weapon).
    *   Scanning an individual mech grants base XP and adds 1 to the species' **Scan Counter (1/5)**.
    *   You must scan **5 different mechs** of the same species to fill the counter to 5/5, which grants a massive bonus XP dump and unlocks the final specialized blueprint for that set.
    *   *Scanning is Tactical:* Scanning alerts the target and initiates combat. Scanning is **not** protected by Poise; *any incoming hit cancels the scan*. This highly incentivizes the **Utility** stat, which increases scan speed, allowing players to scan and draw weapons before the enemy can interrupt them.
    *   *Anti-Powerleveling:* Scan XP is capped by the player's current level. Example: a Level 5 player who sneaks into a late-game zone and scans a Level 50 boss receives only a small bravery bonus (e.g., 200 XP instead of the uncapped 5,000 XP), preserving early-game pacing.
*   **Point Allocation:** Upon leveling up, the player receives two dedicated points:
    1.  **Engineer Point:** Allocated to the player's own Vitality, Agility, Strength, or Utility.
    2.  **Core Point:** Allocated to the Companion Orb's Software Upgrades and Abilities.

## 8. Boss Fights & Part Breaking
Bosses and large Feral Mechs utilize the same stat framework but with massively inflated numbers to create a "David vs. Goliath" feel.
*   **Part HP:** Bosses do not just have one HP bar. Individual parts (e.g., Left Leg, Tail, Weapon Arm) have their own localized HP pools.
*   **Part Breaking & Guaranteed Drops:** When a specific part's HP reaches zero, it shatters. Breaking specific parts **guarantees the drop of specialized materials** tied to that part (e.g., breaking a boss's tail guarantees the "High-Tensile Whipcord" needed to craft the tail weapon once its blueprint is unlocked via scanning).
*   **Downed State:** Shattering a critical part often breaks the boss's overall Poise, causing them to collapse and enter a "Downed" state for 10–30 seconds, exposing a glowing weak point for the player to spam attacks.
*   **CC Builds:** Crowd control (stuns, freezes, slows) is handled *outside* the Poise system via itemized strategy, specifically through the [[Combat System|Primer/Detonator Synergy]] (e.g., applying Cryo-Gel to freeze a boss regardless of its Poise).