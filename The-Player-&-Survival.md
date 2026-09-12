[[Home]] > [[The Player & Survival]]

# The Player & Survival

This pillar defines the vulnerability of the Engineer, the utility of the C.A.S.T. Gauntlet, and the day-to-day loop of staying alive in the world of Terraframe.

## 1. Movement, Dodging & Encumbrance
Because there is no stamina bar, the player cannot spam dodges. Movement is governed by **Animation Commitment**, **Equipped Weight Class**, and **Inventory Encumbrance**.

*   **The Dodge:** Pressing dodge locks the player into an animation that provides i-frames (invincibility) during the middle of the roll or step. The animation's length and speed are scaled by the [[Base Stats & Entity Framework|Agility]] stat.
*   **Equipped Weight Class:** Determined solely by the weight of equipped gear and armor, not by inventory contents. Thresholds between Light, Medium, and Heavy are governed by [[Base Stats & Entity Framework|Vitality]]. Each class has its own dodge animation and i-frame window.
*   **Inventory Carry Capacity:** A separate value from equipped weight class, also governed by [[Base Stats & Entity Framework|Vitality]]. Raising Vitality increases both carry capacity and weight class thresholds.
*   **Autopickup & Tooltips:** The player has a toggleable "Autopickup Vacuum" that automatically gathers nearby items. To prevent accidental overencumbrance, the vacuum shuts off just before the player hits their limit. When looking at a manual pickup:
    *   If picking it up would overencumber the player (and the Logistics Link is not active), the tooltip displays a **[Red Warning Icon]**.
*   **Overencumbrance:** Exceeding carry capacity affects all weight classes identically: movement reduces to a crawl, and the dodge shifts to the heaviest weight class animation, slowed, but retaining its i-frames.
*   **No Free Hyper-Armor:** No weight class grants hyper-armor. Hyper-armor and stagger resistance come only from limited defensive tech and abilities with a short active duration and a long cooldown (the "oh shit button").

## 2. The C.A.S.T. Gauntlet Interaction
The C.A.S.T. (Core Assembly & Salvage Tool) is the Engineer's primary interface with the world. It operates on an **Empty-Hand Contextual** system to keep the UI clean for Steam Deck and Mobile.

*   **The Empty Hand Rule:** If the player has no weapon or tool actively equipped in their hands, pressing the standard Fire/Attack button triggers the C.A.S.T. Gauntlet.
*   **Contextual Beam:** Holding the button fires a physical beam that connects to the target. The game reads what the beam is touching:
    *   *Raw Resource Node:* Enters Thermal Cutter mode (mining).
    *   *Live Feral Mech:* Enters Bio-Scanner mode (scanning for the [[Encyclopedia]]).
    *   *Defeated Feral Mech:* Enters Salvage Winch mode (harvesting specialized parts).
*   If the target moves out of range or breaks line-of-sight, the beam snaps, requiring the player to reposition.

## 3. Food, Buffs & Healing
Following the *Valheim* model, food provides temporary stat buffs rather than acting as a starvation mechanic.

*   **Stat Buffs:** Consuming food temporarily boosts specific base stats (see [[Base Stats & Entity Framework]]).
*   **Healing:** Health regenerates slowly based on food buffs. Burst healing in combat comes from two sources:
    1.  Crafted consumables (e.g., Stim-Packs, Bio-Sutures) equipped on the 10-slot hotbar.
    2.  Crafted **Repair Nanites** for companion parts, applied in the field like a stim-pack (see [[The Companion Mech]]).

## 4. Carry, Logistics & Mod Slots
*   **Companion as Pack Mule:** The Companion Mech has a default cargo capacity governed by the same stat as the player's carry capacity ([[Base Stats & Entity Framework|Vitality]]). This capacity is a **hard cap**; manual transfers that would overencumber the companion are rejected with an error to prevent physics glitches.
*   **Companion Mod Slots:** The Companion possesses utility "Mod Slots" that do not change the mech's visual silhouette. These slots hold accessories that provide passive utility or minor stat bonuses.
*   **The Logistics Link Accessory:** Equipping this Mod Slot enables automated inventory routing:
    1.  *Stacking:* If the Companion is holding a stackable item, any identical item picked up by the player is automatically routed to the Companion.
    2.  *Overflow & Tooltips:* If the player picks up an item that would overencumber them, it is automatically routed to the Companion. The tooltip displays a **[Yellow Warning Icon]** to indicate the player is heavy, but the item is safely routing to the mech. If *both* the player and the companion would be overencumbered, the item defaults to the player, and the tooltip displays a **[Red Warning Icon]**.

## 5. Death, Penalties & Progression Protection
Losing progression in a scanning/crafting game is infuriating. Therefore, **Blueprints, Encyclopedia data, and Core upgrades are NEVER lost on death.**

*   **The Default Penalty:** Upon death, the player drops their physical inventory and hotbar items at the location of their death. They respawn at their base with a temporary Weakened debuff.
*   **Equipped Gear Protection:** Items actively equipped in armor and tool slots (not the hotbar) remain on the player's body.
*   **Customization:** In accordance with the [[Development Philosophy]], death penalties are adjustable by the player through world settings.