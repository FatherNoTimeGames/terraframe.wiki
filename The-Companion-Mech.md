[[Home]] > [[The Companion Mech]]

# The Companion Mech

The Companion Mech is the heart of **Terraframe**. It evolves from a wolf-sized helper into a rideable mount and eventually a fully piloted, heavily armed frame. It is built using a deep "Frankenstein" modular system, allowing the player to mix and match parts scavenged from the world's biomimetic wildlife.

## 1. The Core & The Legs-First Foundation
The **Archivist Orb (The Core)** is not a slotted item; it is the companion character itself. The player builds a physical body *around* the Orb. 

Mech construction follows a **Legs-First** logic. The Legs part is the foundational chassis that dictates the mech's locomotion state machine (walk cycles, speed, turning radius) and exposes a specific **Mounting Tag** that filters which Torsos can be attached to it.
*   **Upright Locomotion (1-2 Mounts):** Bipedal, Centaur, Slither, Hover, Wheels, and Treads share a pool of upright-compatible Torsos (attaching via a pelvis, waist, or flatbed mount).
*   **Quadruped Locomotion (4 Mounts):** Quadrupedal legs (including knuckle-walking Gorilla types) require a broad back mount and draw from a specific pool of Quad-compatible Torsos.

## 2. Torso Types & Socket Layouts
Once the Legs and compatible Torso are selected, the Torso acts as the upper-body root skeleton, dictating the remaining sockets:
*   **Quadruped Torso:** 1 Head slot, 0 Arm slots, and 2 Float slots (Back/Tail and Top/Saddle).
*   **Bipedal/Upright Torso:** 2 Arm slots, 1 Head slot, and 2 to 5 Float slots (Tail, Backpack/Wings, L-Shoulder, R-Shoulder, Head Mount).
*   **Cockpit Torso (Piloting):** Unlocked mid-to-late game. Cockpit torsos come in variants that share identical base stats but differ in slot count and slot types. They have tiered material upgrades (e.g., Iron → Steel). The player sits in the center seat, while the Orb occupies a dedicated dash-mount.

## 3. Arms, Hands, & Shared Arsenal
Arms are nested components that terminate in a **Hand Slot**.
*   **The Hand Slot:** Can house a physical "Hand" manipulator (which grips and wields the exact same weapons and shields the player uses), or a weapon/shield built directly into the arm mesh.
*   **Shared Arsenal:** Because Hand slots grip standard items, the player and Companion share the same crafted weapon pool. 

## 4. Float Slots & Directional Logic
Float slots are universal and can hold literally anything: tails, wings, thrusters, saddles, or mounted heavy guns.
*   **Firing Arcs:** If a mounted gun is placed in a Float slot that does not face forward, the UI warns the player that the firing arc is obstructed or misaligned, but does not restrict placement.

## 5. Mismatched Parts (The Frankenstein Rule)
Because the socket board is highly flexible, players can place parts in slots they weren't designed for.
*   **The Passive Rule:** A part placed in the wrong socket type (e.g., a "Wolf Head" in a Tail Float slot) **loses all Active Skills** (it cannot bite, taunt, or breathe fire from its tail) but **retains all Passive Stat Bonuses** and armor values.
*   **Auto-Rotation:** An Arm with a Hand/Weapon placed in a non-arm Float slot automatically rotates at the shoulder so the weapon can fire outward or around the torso.

## 6. Riding & Piloting: The Evolution Arc
The Companion's role evolves through crafted specialty parts:
*   **Helper (Early):** The player fights on foot alongside a small companion.
*   **Saddle (Mid):** Unlocked via standard material discovery. The saddle functions in any slot that keeps the rider upright (including shoulder mounts on bipeds). Saddle-riding functions exactly like piloting: the mech's stats override the player's.
*   **Cockpit (Mid-to-Late):** Equipping a Cockpit Torso enables full piloting, completing the arc from helper to mount to Gundam.

## 7. Hangar, Profiles, & Logistics
Mech parts are large, heavy machinery. **Parts are not carryable inventory items.** They exist in exactly three states: equipped on an active mech, stored in a Hangar, or scrapped into materials.
*   **The Hangar Gate:** Building a second torso requires a constructed **Hangar**. Without one, the player must scrap their current torso to build a new one. Scrapping parts in the hangar yields a **100% material refund**.
*   **Profiles & Standby:** The Hangar houses complete, unpowered mechs standing in racks. The player can save equipment "Profiles" and easily swap between these physical standby mechs while at the hangar. 
*   **No Remote Summoning:** Swapping profiles requires physically returning to the hangar.
*   **No Field Swapping:** Core structural parts (Legs, Torso, Arms, Head) can only be swapped or scrapped at the Hangar.

## 8. Damage & Field Repairs
*   **Nanite Repairs:** Damaged parts cannot be repaired with raw materials in the field. Instead, the player uses craftable consumable items (e.g., **Repair Nanites**) that act like stim-packs, instantly restoring HP to a damaged mech part.
*   **Stow/Backpack Form:** Large torsos include a Backpack Form where limbs retract. If a mech's HP reaches zero, it collapses into Backpack Form, allowing the player to carry it back to the hangar for part replacement.

## 9. Mod Programs (Passives & Utilities)
Mod slots are modular **Software Programs** or microchips slotted into the Orb's internal memory.
*   **Utility Programs:** Logistics Link (auto-transfer inventory), POI Scanner (minimap lore/chests), Resource Sonar (minimap rare nodes), Scavenger Protocol (auto-salvage scrap), Environmental Plating (biome immunity).
*   **Stat Overclocks:** Pure numerical software boosts (e.g., +15% Attack Speed, +Armor Rating).

## 10. Cosmetic Slots
Inspired by *Gundam Breaker*, the Companion supports purely visual, functionless cosmetic attachments (horns, spikes, vents, lights, ornamental V-fins). These use raycast/anchor logic to be placed freely anywhere on the mech's mesh. They provide zero gameplay stats.

## 11. Orb Personality & Behavior
The Orb is **completely silent outside of tutorials**. Personality emerges from the body the player builds:
*   **Animal Heads:** A wolf or dog head causes the mech to bark, growl, and move with natural canine behavior, especially in idle animations.
*   **Humanoid Heads:** Remain silent and stoic. Personality for humanoid builds must come from cosmetics and player projection.

## 12. Scanning & The Species Blueprint Set
Because wild mechs have fixed part counts, the 1/5 scanning rule is generalized to a **Species Blueprint Set**. 
*   The [[Encyclopedia]] tracks the scan counter per species. 
*   Scanning all parts of a wild mech's specific set grants the massive XP dump and unlocks the final, specialized blueprint needed to craft the companion's equivalent part.