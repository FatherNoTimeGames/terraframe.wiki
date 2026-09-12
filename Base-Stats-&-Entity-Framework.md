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

## 4. Companion Progression: Parts vs. Core
The Companion's capabilities are derived from three distinct sources:

*   **Parts (The Body / Base Stats & Active Skills):** Physical parts (legs, torso, arms, head, floats) provide the *Flat Base Integer Stats*, determine the mech's Weight Class, and grant **Active Skills** (e.g., a shield arm grants a Taunt; hover thrusters grant a Dash). Base stats increase when the player crafts and equips higher-tier parts, not via XP.
*   **The Core (The Brain / Software Budget):** The Archivist Orb gains XP alongside the player via the unified Engineer Level. **Core Points are spent to install and upgrade Mod Programs** (passive software: utilities and stat overclocks), and Orb level gates how many Mod Slots are active. The Core grants no active abilities of its own.
*   **See [[The Companion Mech]]** for socket layouts, hangar rules, and the Mod Program list.

## 5. Poise & The Interruption System
There is no separate "Posture Bar." Stagger is handled via a hidden Poise comparison, functioning as an interruption mechanic.
*   **Poise Damage:** Every attack generates Poise Damage, scaled by the weapon's weight and the attacker's Strength.
*   **Poise Threshold:** Every entity has a Poise value. If `Incoming Poise Damage > Defender's Poise`, the defender's current animation is canceled, and they are locked into a ~0.5s stagger/recovery animation.
*   **Weight Class i-frames (The Inversion):** Dodging relies on i-frames (invincibility frames) tied to equipped weight, not Agility:
    *   *Light Load:* Furthest dodge distance, but the **shortest** i-frame window. Relies on physically outrunning the attack via positioning.
    *   *Medium Load:* Average dodge distance, moderate i-frame window.
    *   *Heavy Load:* Shortest dodge distance (a quick side-step or armored brace), but the **longest** i-frame window. Relies on precise timing to turn armored mass into the attack and absorb it invincibly.
*   **No Free Hyper-Armor:** No weight class grants hyper-armor outside of its dodge i-frames. Hyper-armor and stagger immunity come only from limited defensive tech and abilities with a short active duration and a long cooldown (the "oh shit button"), per [[The Player & Survival]].

## 6. Unified Progression & XP
The player and the companion share a single "Engineer Level" and XP bar, preventing the companion from out-leveling the player and simplifying the UI.

*   **XP Sources:**
    *   *Scanning:* Large XP burst and blueprint unlocks (see the Species Blueprint Set below).
    *   *Defeating/Salvaging:* Standard XP scaled to the enemy's tier.
    *   *Crafting:* Small XP trickle (rewards factory usage).
    *   *Base Building:* **Zero XP** (prevents macro-grinding via wall placement).
*   **The Species Blueprint Set:** Every species has a fixed set of scannable parts (e.g., 5 for small mechs, up to 8 for bosses). Scanning an individual mech grants base XP and adds 1 to that species' **Scan Counter**. Scanning as many *different individuals* as the set size completes the set, granting a massive bonus XP dump and unlocking the final specialized blueprint.
    *   *Scanning is Tactical:* Scanning alerts the target and initiates combat. Scanning is **not** protected by Poise; *any incoming hit cancels the scan*. This highly incentivizes the **Utility** stat.
    *   *Anti-Powerleveling:* Scan XP is capped by the player's current level. A Level 5 player scanning a Level 50 boss receives only a small bravery bonus, preserving early-game pacing.
*   **Point Allocation:** Upon leveling up, the player receives two dedicated points:
    1.  **Engineer Point:** Allocated to the player's own Vitality, Agility, Strength, or Utility.
    2.  **Core Point:** Spent on Companion Mod Programs and software capacity (see Section 4).

## 7. Boss Fights & Part Breaking
Bosses and large Feral Mechs utilize the same stat framework but with massively inflated numbers to create a "David vs. Goliath" feel.
*   **Part HP:** Bosses do not just have one HP bar. Individual parts (e.g., Left Leg, Tail, Weapon Arm) have their own localized HP pools.
*   **Part Breaking & Guaranteed Drops:** When a specific part's HP reaches zero, it shatters. Breaking specific parts **guarantees the drop of specialized materials** tied to that part upon salvaging the corpse with the C.A.S.T. Gauntlet.
*   **Exposed State:** Shattering a critical part collapses the enemy into a Downed state; for the **Exposed State** (10–30s) the exposed weak point takes bonus damage.
*   **CC Builds:** Crowd control (stuns, freezes, slows) bypass Poise entirely and are handled by itemized strategy, specifically through the [[Combat System|Primer/Detonator Synergy]].