# Embers Foundry — Transition Video Resources

All section plates (`1344×752` PNG) and the existing Hero → Courtyard reference clip are stored in this folder.

## Target Video Format (matches `transition-00-to-01.mp4`)
- **Codec / Container**: H.264 MP4, no audio
- **Resolution / Aspect**: `1280×720` (`16:9`)
- **Duration / FPS**: `5 s`, `24 fps` (121 frames), single continuous unbroken camera move with no cuts

## Existing Reference Video
- **`transition-00-to-01.mp4`** — `00-hero-forges.png` → `01-courtyard.png` (Kling 3.0 camera arc to the right)

## Transition Videos Needed (First Frame → Last Frame)

1. **`transition-01-to-02.mp4`** (`01-courtyard.png` → `02-deep-halls.png`)
   - **Prompt**: *Single continuous unbroken cinematic steadicam shot. Start on the three-quarter stone courtyard facing the iron torii gate, dolly smoothly forward through the open iron bars toward the glowing molten copper core, pushing directly into the vast dark basalt forge hall with carved pillars and diagonal skylight shaft. Flickering brazier flames, wet slate floor reflections, no cuts.*

2. **`transition-02-to-03.mp4`** (`02-deep-halls.png` → `03-relics.png`)
   - **Prompt**: *Single continuous unbroken cinematic tracking shot. Glide smoothly forward and arc right past the carved basalt pillars of the forge hall toward the glowing furnace arch, entering the lantern-lit timber foundry workshop with long worktables, hanging iron lanterns, and forged steel tools. Warm copper glow, dark obsidian shadows, no cuts.*

3. **`transition-03-to-04.mp4`** (`03-relics.png` → `04-braziers.png`)
   - **Prompt**: *Single continuous unbroken cinematic camera push. Move steadily down the lantern-lit workshop aisle past the timber benches toward the glowing hearth, narrowing focus onto the heavy iron anvil with a white-hot molten steel bar and rising orange sparks. Warm ember light, dark stone forge interior, no cuts.*

4. **`transition-04-to-05.mp4`** (`04-braziers.png` → `05-ashes.png`)
   - **Prompt**: *Single continuous unbroken cinematic camera pull-back and drift. Pull slowly back and sweep right from the sparking iron anvil as floating embers drift into cooling wisps of smoke, revealing the quiet subterranean basalt cooling sanctum with shallow ash beds, smoldering stone troughs, wet reflective slate floor, and narrow overhead skylight slit. No cuts.*

## Optional Direct Card-Click Transitions (from Section 2 Courtyard)
- **`transition-01-to-03.mp4`** (`01-courtyard.png` → `03-relics.png`)
- **`transition-01-to-04.mp4`** (`01-courtyard.png` → `04-braziers.webp` / `04-braziers.png`)

Once the `.mp4` files are placed in this folder, ask me to wire them into [index.html](../index.html) using the WebCodecs frame-cached scrubber.
