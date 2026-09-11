[[Home]] > [[Art & Audio Direction]]

# Art & Audio Direction

This page defines the visual and auditory constraints of **Terraframe**. Because the game targets Steam Deck and mobile first, all art and audio decisions must prioritize performance, readability, and modularity.

## 1. Visual Identity & Inspiration
**Terraframe** utilizes a **"Modernized PS1"** aesthetic. This means stable geometry (no PS1 vertex snapping or affine texture warping), low-poly blocky forms, and hand-painted chunky textures, similar to *Valheim*.

*   **Mech Progression:** The visual design of the mechs reflects the player's technological progression. 
    *   *Early/Mid-Game:* 1970s *Mobile Suit Gundam* aesthetic. Blocky, utilitarian, exposed pipes, heavy rivets, and visible welds.
    *   *Late-Game:* *Iron-Blooded Orphans* aesthetic. Sleeker, more aggressive, curved armor plating, and refined joints as the player reaches the Machina Vitalis.
*   **Tone:** Lonely and mysterious, yet hostile and industrial. The world is a graveyard of human ambition being overwritten by mechanical nature.

## 2. Rendering Recipe (Godot 4)
*   **Resolution:** The game renders at **Native Resolution** by default for crisp readability on mobile and Steam Deck. 
*   **Retro Mode Slider:** An optional settings slider that lowers the internal render resolution (e.g., to 50%) and applies nearest-neighbor upscaling and optional hardware dithering for a crunchy, authentic retro-PS1 look.
*   **Fog & Culling:** Biome-tinted distance fog is used heavily to mask draw-distance culling and LOD (Level of Detail) transitions. This preserves performance on mobile while adding atmospheric depth (e.g., green-gold haze in the Prototype Zone, rust/dust in the Wastes). When the player unlocks flight, fog depth and culling distances are dynamically increased.
*   **Lighting & Shadows:** Real-time dynamic shadows are limited to a single low-res cascaded sun shadow on PC/Deck, and replaced with fake blob-shadows on mobile. Terrain relies on stylized, mostly unlit rendering, while static props and player-built structures use **Baked Ambient Occlusion (AO)** and **Vertex Painting** to add depth and grime to flat, low-poly textures.

## 3. Modeling & Texturing Workflow
*   **Tools:** The primary modeling and texturing tool is **BlockBench**, optimized for tablet workflows. Blender is reserved only for complex curved assets if absolutely necessary.
*   **Textures:** Textures are hand-painted at low resolutions. "Modernized PS1" does not mean a restricted color palette; gradients and painterly techniques are encouraged.
*   **Texture Atlasing (Part Sets):** To minimize draw calls on mobile, modular mech parts are grouped into **"Sets"** on a single texture atlas (e.g., 256x256 or 512x512). The player can mix and match parts from different sets to build a "Frankenstein" mech, or equip a full matching set. 

## 4. Audio Direction
*   **Exploration (Melancholic Industrial):** Ambient, lonely soundscapes featuring distant machine hums, wind, and subtle acoustic elements. It emphasizes the isolation of the Engineer.
*   **Combat (Gritty Metal):** Heavy, driving instrumental metal (Djent, Industrial, Symphonic). Inspired by Andrew Hulshult (*Nightmare Reaper*), the combat music is aggressive, percussive, and visceral, matching the heavy, weight-based combat system. Pure synth is avoided in favor of distorted guitars and heavy drums.
*   **SFX Language:** Mechs do not sound like sci-fi lasers. They sound like **heavy construction equipment**. Audio cues rely on hissing hydraulics, whining servos, grinding metal, and heavy pneumatic thuds. The C.A.S.T. Gauntlet sounds like a high-tech welding torch mixed with a heavy camera shutter.

*(Note: UI/UX design, including the HUD, inventory, and Dead Space-style piloting rig, has been moved to its own dedicated pillar: [[UI & UX]].)*