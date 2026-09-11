[[Home]] > [[Combat System]]

# Combat System

Combat in [[Terraframe]] is **Action-Tactical**. It relies on positioning, weight classes, animation commitment, and synergistic teamwork between the [[Engineer|The Player & Survival]] and the [[Companion Mech|The Companion Mech]]. It draws inspiration from the deliberate combat of *Dark Souls* and the tactical weakness-hunting of *Monster Hunter*.

## 1. Core Stats (No Stamina)
Stamina is removed entirely to prevent late-game irrelevance. Actions are limited by physical commitment (animation locks), weight, and momentum. All combat math uses the shared framework on [[Base Stats & Entity Framework]]:

*   [[Vitality|Base Stats & Entity Framework]]: HP, Equip Load (Weight Class thresholds), Carry Capacity, and Poise.
*   [[Agility|Base Stats & Entity Framework]]: Movement speed, dodge animation speed, and attack speed. Does **not** govern i-frames.
*   [[Strength|Base Stats & Entity Framework]]: Melee damage, Poise Damage, armor-breaking power, and Draw Weight qualification for heavy ranged weapons.
*   [[Utility|Base Stats & Entity Framework]]: Scan, salvage, craft, and repair speed. Combat-relevant because any incoming hit cancels an in-progress scan.

## 2. Controls & UI
Designed with Steam Deck and Mobile in mind; the UI relies on context and standard survival layouts.
*   **The 10-Slot Hotbar:** Holds kinetic weapons, traps, and elemental grenades. Swapping is tied to enemy weaknesses.
*   **The Empty Hand Rule:** When no weapon or tool is equipped, the Fire button (held) operates the [[C.A.S.T. Gauntlet|The C.A.S.T. Gauntlet]] in contextual mode (mine / scan / salvage). The gauntlet is not a weapon: it deals fixed, negligible damage and bounces off armor plating.
*   **Radial Command Menu (Toggle Pause):** Pressing the command button opens a radial menu and **pauses the game**, allowing tactical, panic-free orders to the Companion (e.g., *Use Detonator Skill, Taunt, Guard, Harvest*).

## 3. Attacks: Melee vs. Ranged
Melee and ranged are balanced by giving each a different tactical cost, not different stat scaling.
*   **Melee — Light & Heavy:** Tap = Light attack (fast, low commitment). Hold = Heavy attack (charged, slow, high Poise Damage and armor-breaking). Base behavior varies by weapon type; special weapons may replace or modify the Heavy attack's function (e.g., a pile-bunker whose Heavy fires an armor-piercing spike).
*   **Ranged — Zoom/ADS:** Ranged weapons have no weapon skill; instead they have a Zoom / Aim Down Sights mode that increases accuracy and damage but heavily reduces movement speed (or roots the player). This removes the defensive kiting advantage of ranged builds.
*   **Draw Weight:** Heavy ranged weapons (e.g., rivet-cannons, scrap-railguns) carry flat Strength requirements to equip. Light ranged weapons are usable by any build but deal lower damage. Ranged damage itself is flat / item-tier based and does not scale with Strength.
*   **Animation Commitment:** Melee swings and ranged firing/reloads both lock the player into their animations. A miss is punished by recovery frames.

## 4. Animation Commitment & Weight Classes
Combat is paced by animation locks rather than a stamina bar. Weight Class is determined solely by equipped gear (not inventory contents), with thresholds governed by [[Vitality|Base Stats & Entity Framework]].

*   **The i-Frame Inversion:** Dodge invincibility is tied to Weight Class, not Agility:
    *   *Light:* Furthest dodge distance, **shortest** i-frame window. Defends via positioning.
    *   *Medium:* Average dodge distance, moderate i-frame window.
    *   *Heavy:* Shortest dodge distance (side-step / armored brace), **longest** i-frame window. Defends via timing.
*   **Overencumbrance:** Exceeding carry capacity reduces movement to a crawl and shifts the dodge to the heaviest class animation (slowed, i-frames retained). See [[The Player & Survival]].
*   **No Free Hyper-Armor:** No weight class grants hyper-armor. Hyper-armor and stagger immunity come only from limited defensive tech and abilities with a short active duration and a long cooldown (the "oh shit button").
*   **No Heat on Physical Weapons:** Heat gauges are not used for physical weapons; heat is reserved for specific late-game energy modules and the Companion's reactor.

## 5. Poise, Interruption & Part Breaking
There is no visible Posture bar. Stagger is a hidden Poise comparison functioning as an interruption mechanic (full math on [[Base Stats & Entity Framework]]).
*   **Interruption:** If incoming Poise Damage exceeds the defender's Poise, the defender's current animation is canceled and they enter a ~0.5s stagger/recovery. This applies symmetrically to player, Companion, and enemies.
*   **Scans Are Fragile:** Scanning is never protected by Poise; any incoming hit cancels an in-progress scan.
*   **Armor Plating:** Hits on armored fronts deal reduced damage and little Poise Damage. Primer/Detonator reactions or heavy kinetic hits break plating, exposing glowing internal wiring (weak points).
*   **Part HP & Downed State:** Bosses and large feral mechs have per-part HP pools. Shattering a part collapses the enemy into a Downed state; for the **Exposed State** (10–30s) the exposed weak point takes bonus damage.
*   **Guaranteed Salvage:** When a part is broken, the specialized material used to build that part is guaranteed upon salvaging the corpse with the C.A.S.T. Gauntlet. There is no special ability or extra step involved.

## 6. Primer/Detonator Synergy
Combat rewards coordination between the Engineer and the Companion.
*   **Primers:** Status effects applied to enemies (e.g., Oil Slick, Rust Acid, Cryo-Gel), usually applied by the Engineer via the hotbar. Primer fluids are refined from harvested Swarm drone fluids (e.g., Cryo-Gel from scrubber coolant), tying combat crafting into the salvage loop. See [[Resources & Materials]].
*   **Detonators:** Heavy elemental or kinetic reactions triggered by the Companion's modules via the Radial Menu (e.g., Spark, Thermal Bite, Heavy Impact).
*   *Example:* The Engineer shoots a drone with Cryo-Gel (Primer). The player commands the Companion to use a Hammer-Arm strike (Detonator), shattering the frozen joint and exposing the core.
*   **CC Outside Poise:** Stuns, freezes, and slows bypass Poise entirely and are handled by itemized Primer/Detonator strategy.

## 7. Threat (Aggro)
Enemy focus is managed by a hidden MMO-style Threat meter.
*   **Generation:** Heavy attacks, taunts, and Detonator reactions generate high Threat; light attacks and ranged fire generate less.
*   **Companion Cores:** A Guardian-type Core generates massive Threat on every attack, pulling enemy focus onto the Companion; a Striker-type Core generates low Threat, letting the Engineer tank or flank. See [[The Companion Mech]].
*   **Multiplayer-Ready:** Threat is tracked per entity so future co-op players each generate and hold their own aggro. See [[Development Philosophy]].