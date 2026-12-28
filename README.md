<p align="center"><img src="images/cover.png" width="100%" alt="THE SEVENTH FATHOM — a lone boat between ink-green breakers on an old sea chart"></p>

<p align="center">Created and developed by Swapnil Ghosh, solo indie developer</p>

<p align="center"><strong>The sea is easier to measure than to fathom.</strong></p>

<p align="center">
<img src="images/tag0.png" width="103" alt="Godot 4.8">
<img src="images/tag1.png" width="103" alt="macOS">
<img src="images/tag2.png" width="103" alt="Windows (beta)">
<img src="images/tag3.png" width="103" alt="Chapter 1">
<img src="images/tag4.png" width="103" alt="Version 1.0">
</p>

<p align="center">
<a href="https://github.com/Swapnil-Ghosh06/the-seventh-fathom/releases/latest"><img src="images/mac.png" width="240" alt="Download for Mac"></a>
<a href="https://github.com/Swapnil-Ghosh06/the-seventh-fathom/releases/latest"><img src="images/win.png" width="240" alt="Download for Windows (beta, not tested on a real PC yet)"></a>
<a href="https://github.com/Swapnil-Ghosh06/the-seventh-fathom/issues/new?template=join.md"><img src="images/crew.png" width="240" alt="Join the crew"></a>
</p>

<p align="center"><em>Free to play · First-person pirate adventure · Chapter 1, version 1.0<br>Windows (beta, not tested on a real PC yet)</em></p>

## ![The Legend](images/leaf0.png)

![An opening-film painting of Poseidon rising above the people at the water’s edge, trident in hand](images/legend.jpg)

<p align="center">
Every winter the sea took houses.<br>
One winter, the people asked it to stop.<br>
No two sailors agree on what rose from the waves.<br>
They agree on the name. Poseidon.<br><br>
<em>What did they hear that winter?</em>
</p>

## ![See It Move](images/leaf1.png)

<p align="center"><a href="https://youtu.be/PxYaS9p4MlA"><img src="images/trailer.webp" width="100%" alt="Chapter 1 trailer — Port Solace, the Wayfarer in a squall, a jungle duel and the temple bell"></a></p>

<p align="center"><a href="https://youtu.be/PxYaS9p4MlA"><strong>▶ Watch the Chapter 1 trailer with sound on YouTube · 1:05</strong></a><br>
<sub>Music · <a href="https://pixabay.com/music/world-ancient-temple-mysterious-ethnic-music-587426/">Ancient Temple Mysterious Ethnic Music</a> by alex-morgan</sub><br>
<sub>Narration made with elevenlabs.io · Morgana</sub><br>
<sub>Film paintings · Swapnil Ghosh with Google Gemini</sub></p>

<p align="center"><img src="images/swell.gif" width="49%" alt="A little boat pitches through curling waves in the opening legend"> <img src="images/bell.gif" width="49%" alt="A guardian raises a bronze bell as a painted breaker towers overhead"></p>
<p align="center"><em>From the opening film · silent loops</em></p>

## ![Chapter 1](images/leaf2.png)

**Take the wheel of the Wayfarer.** Read the gaps in the reefs. Too much sail in a hard turn can capsize her. When the timber groans, ease the wheel and shorten sail. You have about three seconds.

![At the wheel between jagged reefs in a squall](images/voyage_spires.jpg)

**Draw steel.** Block the first cut, step aside and thrust. Or slip through the ferns. A perfectly good sword can have a quiet afternoon.

![First-person sword fight with two scouts in a sunlit jungle clearing](images/steel.jpg)

**Solve the drowned temple.** Read the stonework. Follow the waterline. Find the rope and ring a bell that nobody should have touched.

![A path of worn stones leads into the sunlit temple court](images/court_entrance.jpg)

## ![Below the Temple](images/leaf3.png)

<p align="center"><strong>The steps go deeper than the daylight.</strong></p>

![The last strip of daylight on a flight of wet stone steps](images/steps.jpg)

<p align="center"><em>Would you pull the rope a second time?</em></p>

## ![Seven Chapters](images/leaf4.png)

![A brass compass rose with seven sockets. Only I is lit.](images/chart.png)

<p align="center"><strong>I · Play Chapter 1</strong></p>

| Sealed | In the margin | |
| --- | --- | --- |
| II | The ink is still wet. | Coming later |
| III | A knot tied from the inside. | Coming later |
| IV | The wind has a handwriting. | Coming later |
| V | Someone counted the echoes. | Coming later |
| VI | A page sewn shut with red thread. | Coming later |
| VII | No room left in the margin. | Coming later |

## ![Under the Hull](images/leaf5.png)

The ship feels the sea at **eight points**. Four down each side. A wave can lift the bow while the stern is still in the trough.

~~~mermaid
flowchart TD
    T["TideManager · water level"] --> W["Waves · clock and four waves"]
    W --> H["CPU · height_at"]
    W --> G["GPU · shader uniforms"]
    H --> B["Eight hull samples"]
    G --> S["Water surface"]
~~~

**One tide.** TideManager sets the level. The physics code and vertex shader evaluate matching waves from the same parameters. The spray gets no vote.

**On shore.** MultiMesh instances batch market goods. Occlusion culling skips hidden geometry in port. A graphics setting controls volumetric fog where the scene supports it.

**Behind the paintings.** On a first visit, the loader prepares materials in stages. Even a leaf gets a rehearsal for the way it’s drawn in a crowd.

## ![Ship’s Log](images/leaf6.png)

<p align="center"><strong>Problems that nearly sank us</strong></p>

<details><summary><b>01 · Eighteen seconds of very still life</b></summary>

**Problem** — The first island visit froze the picture for 18 seconds.

**Cause** — Building a collision shape waited on unfinished shader work. A background window running at 10 FPS had given the workers time to catch up and hidden the fault.

**Fix** — Check that every worker can take another small job before building. Measure with the window in front.

**Still at large** — A normal new game no longer freezes there. On a very first start, choosing **Continue** straight into the temple still can. Three fixes went in after it. The painting won all three rounds. The first **New game** has the same habit: before the town the picture stands still for about 14 seconds, once. It has not crashed.

</details>

<details><summary><b>02 · The journal took a vow of silence</b></summary>

**Problem** — After a loading change the journal opened on black pages.

**Cause** — The loading screen could draw before the letters were painted. The game kept a copy of the empty page.

**Fix** — Wait one frame, request a fresh draw of each page and copy it only after rendering finishes.

</details>

<details><summary><b>03 · We found an ocean in a tree</b></summary>

**Problem** — For several metres inside a root tunnel, the island vanished.

**Cause** — The tunnel showed its outside faces. The camera also switched landscapes midway across two pieces of ground.

**Fix** — Render the inside and keep both pieces of floor visible through the bend.

</details>

<details><summary><b>04 · The wheel outran the hands</b></summary>

**Problem** — The wheel looked weightless when the player changed course.

**Cause** — Its angle followed the steering value directly.

**Fix** — Give the visible wheel a damped spring and a speed limit of 2.3 radians per second. Let it coast a little when released.

</details>

<details><summary><b>05 · A cliff cut with a bread knife</b></summary>

**Problem** — Look west from a harbour doorstep and the coast ended in a perfect vertical slice.

**Cause** — The end of a rectangular cliff was visible from street level.

**Fix** — Overlap two scanned rocks at the cut. Check it from the doorstep.

</details>

<details><summary><b>06 · The fastest reader in the jungle</b></summary>

**Problem** — A walking lesson and a spoken line competed for the same patch of screen near the scouts.

**Cause** — Two independent hints occupied neighbouring rows just as the encounter began.

**Fix** — Give speech the upper row and move the shared control hint below it. Check both while fighting.

</details>

<details><summary><b>07 · Even the pause menu had orders</b></summary>

**Problem** — The current objective and a character’s name shone through Settings.

**Cause** — Opening the menu hid control hints but left the guide layer visible.

**Fix** — Put the guide in a group the menu can hide on opening and restore on closing.

</details>

## ![The Captain](images/leaf7.png)

**Swapnil Ghosh** is the solo indie developer behind THE SEVENTH FATHOM. The idea, story, art direction, development, playtests and final calls are his. His shipyard is a MacBook Air M3.

He works openly with AI tools. **Claude Code** and **Codex** help write and debug the game. He makes the film paintings with **Google Gemini** and the narrator’s voice with **ElevenLabs**.

## ![Join the Crew](images/leaf8.png)

Can you try the game on a Windows PC or another Mac? Tell us what happened on the first launch, even if nothing went wrong.

There’s also room for sound designers, musicians, 3D artists, Godot developers and writers.

[**I want to join**](https://github.com/Swapnil-Ghosh06/the-seventh-fathom/issues/new?template=join.md) · [**Report a bug**](https://github.com/Swapnil-Ghosh06/the-seventh-fathom/issues/new?template=bug.md)

## ![Install](images/leaf9.png)

[Get Chapter 1, version 1.0](https://github.com/Swapnil-Ghosh06/the-seventh-fathom/releases/latest) and choose your system under **Assets**.

**Mac · Apple silicon M1 or newer**<br>
Unzip the download. Drag **THE SEVENTH FATHOM** into Applications and open it. If macOS can’t verify the app, click **Done**. Only if you trust the download, go to **System Settings → Privacy & Security → Open Anyway** and confirm.

**Windows (beta, not tested on a real PC yet) · Windows 10 or 11 · 64-bit · Vulkan graphics**<br>
Choose **Extract All**. Keep the EXE and PCK files together. Run the EXE from the extracted folder.

**Tested on a MacBook Air M3.** First visits take about half a minute each on that Mac, up to 50 seconds for the island. Shader preparation happens once per place for this build. Later visits took 3–8 seconds.

**Known problem:** in the very first New game the loading picture can stand still for about 15 seconds, once. It has not crashed. Please wait.

<details><summary><b>Default controls · ashore, at sea and in a fight</b></summary>

| Action | Keys |
| --- | --- |
| Move, look, sprint, jump | WASD · mouse · Shift · Space |
| Walk quietly | Hold Option on Mac or Alt on Windows |
| Examine, talk or ring | E |
| Compass, goal, menu | Hold Q · Tab · Esc |
| Skip a film | Hold E |
| More or less sail, steer, anchor | W/S · A/D · Space |
| Draw or sheathe | R |
| Strike, power strike, block | Left click · hold left · hold right |
| Quick step, thrust, shoulder push | F · X · Z |

The game saves automatically. Change bindings in Settings.

</details>

## ![Credits](images/leaf10.png)

To everyone who recorded a creaking hull, scanned a salt-worn rock or drew a single letter by hand, thank you. You gave this coast its small, convincing details.

<details><summary><b>Music & field recordings · Pixabay</b></summary>

[Pixabay Content License](https://pixabay.com/service/license-summary/) · Edited for the game. † indicates a provisional match by duration. ‡ indicates a link reconstructed from the item number.

- [No Sun for the Crow](https://pixabay.com/music/no-sun-for-the-crow-157221/) ‡ — lorenzobuczek
- [Chinese Cinematic Mystery](https://pixabay.com/music/chinese-cinematic-mystery-648800/) ‡ — openmindaudio
- [Hopeful Nostalgic – Acoustic Folk Version](https://pixabay.com/music/acoustic-group-hopeful-nostalgic-acoustic-folk-version-448769/) † — [Sonican](https://pixabay.com/users/sonican-38947841/)
- [Japanese battle](https://pixabay.com/music/adventure-japanese-battle-164989/) † — account 38534292
- [Ancient Temple Mysterious Ethnic Music](https://pixabay.com/music/world-ancient-temple-mysterious-ethnic-music-587426/) † — [alex-morgan](https://pixabay.com/users/alex-morgan-54692529/)
- [Mountain Forest Birds Singing](https://pixabay.com/sound-effects/mountain-forest-birds-singing-no-copyright-infinite-556890/) ‡ — wr-sound-library
- [Cinematic Drums Chase Scene - Battles End](https://pixabay.com/music/build-up-scenes-cinematic-drums-chase-scene-battles-end-133601/) — Keyframe_Audio
- [Dark Despair Sad Dramatic Tragic Piano Cello](https://pixabay.com/music/modern-classical-dark-despair-sad-dramatic-tragic-piano-cello-545572/) — Denis-Pavlov-Music

**Earlier studies and unused recordings** · Same library, outside the current soundtrack.

- [Rain and Thunder](https://pixabay.com/sound-effects/rain-and-thunder-585635/) ‡ — loswin23
- [Summer Birds](https://pixabay.com/sound-effects/summer-birds-606738/) ‡ — wvhalfpint
- [Dark Ruins Exploration Cinematic Mystery](https://pixabay.com/music/dark-ruins-exploration-cinematic-mystery-332074/) ‡ — luis_humanoide
- [Chaves Bell](https://pixabay.com/sound-effects/chaves-bell-592030/) ‡ — seibancuadrado

</details>

<details><summary><b>The shore, the deck and the blade · sound artists</b></summary>

Freesound and OpenGameArt · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) · Selected, cut and mixed for play.

- [Gentle ocean waves fizzing bubbles 2.WAV](https://freesound.org/people/jackmichaelking/sounds/610325/), jackmichaelking
- [harbour, seagulls-48k.wav](https://freesound.org/people/Further_Roman/sounds/208074/), Further_Roman
- [S13-06 Crowd walla at outdoor farmers’ market.wav](https://freesound.org/people/craigsmith/sounds/675026/), craigsmith
- [rain.aif](https://freesound.org/people/palem/sounds/29561/), palem
- [JM_NATURAL ELEMENTS_Waterfall 01 - Medium.wav](https://freesound.org/people/Julien_Matthey/sounds/463265/), Julien_Matthey
- [Jungle Sounds Background Ambience 1](https://freesound.org/people/paulprit/sounds/724054/), paulprit
- [Strong Winds inside house 01](https://freesound.org/people/khenshom/sounds/623604/), khenshom
- [boat knocks fiberglass water laps on hull.flac](https://freesound.org/people/kyles/sounds/637206/), kyles
- [Some_Thunders.flac](https://freesound.org/people/Samot_Ekschotz/sounds/375999/), Samot_Ekschotz
- [Thunder 11](https://freesound.org/people/LukaCafuka/sounds/795410/), LukaCafuka
- [Seabirds - Ring-billed Gull; Single Call, Take 2](https://freesound.org/people/TheKingOfGeeks360/sounds/861350/), TheKingOfGeeks360
- [G27-11-Ship Creaks.wav](https://freesound.org/people/craigsmith/sounds/438357/), craigsmith
- [flag.wav](https://freesound.org/people/GeorgeHopkins/sounds/448975/), GeorgeHopkins
- [RAH_Flapping_Fabric_3.flac](https://freesound.org/people/_earthbound_/sounds/57280/), \_earthbound\_
- [Voice_Man_hey_calling_far_away_shout.wav](https://freesound.org/people/ValentinPetiteau/sounds/557375/), ValentinPetiteau
- [Footsteps Walking On Wooden Floor Medium Pace.wav](https://freesound.org/people/ralph.whitehead/sounds/565716/), ralph.whitehead
- [walking on stone](https://freesound.org/people/HyperFoley/sounds/792077/), HyperFoley
- [Footsteps Water 01](https://freesound.org/people/aglinder/sounds/265582/), aglinder
- [Footsteps in shallow beach water](https://freesound.org/people/nickcase/sounds/553159/), nickcase
- [Solo seagull sound effects](https://opengameart.org/content/solo-seagull-sound-effects), Rango Mango
- [Dog barking (mono)](https://opengameart.org/content/dog-barking-mono), HaelDB
- [Sword Clash.wav](https://freesound.org/people/Bird_man/sounds/275159/), Bird_man
- [Sword Clash](https://freesound.org/people/loudernoises/sounds/334169/), loudernoises
- [Swords Clash - High Quality #2](https://freesound.org/people/Christopherderp/sounds/364530/), Christopherderp
- [Sword_Clash (7).wav](https://freesound.org/people/JohnBuhr/sounds/326868/), JohnBuhr
- [R26-28-Sword Whooshes.wav](https://freesound.org/people/craigsmith/sounds/481951/), craigsmith
- [body_hit.wav](https://freesound.org/people/insanity54/sounds/276600/), insanity54
- [Punch Sounds](https://freesound.org/people/uEffects/sounds/208791/), uEffects
- [Jacket Rustle_Aggressive 2.wav](https://freesound.org/people/jaredpass24/sounds/235243/), jaredpass24
- [Grunting effort pushing something.wav](https://freesound.org/people/DeqstersLab/sounds/680135/), DeqstersLab
- [Male Heavy Breathing.wav](https://freesound.org/people/fadyhaddad/sounds/474647/), fadyhaddad

</details>

<details><summary><b>Stone, timber, brass and sky · scans</b></summary>

[Poly Haven](https://polyhaven.com/) · [CC0](https://polyhaven.com/license). **Individual scan artist credits are missing from the project record.** The links use the source asset IDs.

**Models**<br>
[Fern 02](https://polyhaven.com/a/fern_02) · [Anthurium Botany 01](https://polyhaven.com/a/anthurium_botany_01) · [Calathea Orbifolia 01](https://polyhaven.com/a/calathea_orbifolia_01) · [Pachira Aquatica 01](https://polyhaven.com/a/pachira_aquatica_01) · [Rock Moss Set 01](https://polyhaven.com/a/rock_moss_set_01) · [Rock Moss Set 02](https://polyhaven.com/a/rock_moss_set_02) · [Rock Face 01](https://polyhaven.com/a/rock_face_01) · [Rock Face 02](https://polyhaven.com/a/rock_face_02) · [Coastal Cliff 02](https://polyhaven.com/a/coastal_cliff_02) · [Treasure Chest](https://polyhaven.com/a/treasure_chest) · [Wooden Barrels 01](https://polyhaven.com/a/wooden_barrels_01) · [Brass Diya Lantern](https://polyhaven.com/a/brass_diya_lantern)

**Surfaces and light**<br>
[Bark Brown 02](https://polyhaven.com/a/bark_brown_02) · [Dark Rock 02](https://polyhaven.com/a/dark_rock_02) · [Forest Ground 04](https://polyhaven.com/a/forest_ground_04) · [Forrest Ground 01](https://polyhaven.com/a/forrest_ground_01) · [Mossy Rock](https://polyhaven.com/a/mossy_rock) · [Palm Tree Bark](https://polyhaven.com/a/palm_tree_bark) · [Rock Boulder Dry](https://polyhaven.com/a/rock_boulder_dry) · [Wood Peeling Paint Weathered](https://polyhaven.com/a/wood_peeling_paint_weathered) · [Worn Rock Natural 01](https://polyhaven.com/a/worn_rock_natural_01) · [Coast Sand 01](https://polyhaven.com/a/coast_sand_01) · [Damp Beach Sand](https://polyhaven.com/a/damp_beach_sand) · [Weathered Brown Planks](https://polyhaven.com/a/weathered_brown_planks) · [Rusty Metal 02](https://polyhaven.com/a/rusty_metal_02) · [Rough Plaster 03](https://polyhaven.com/a/rough_plaster_03) · [Brown Mud 03](https://polyhaven.com/a/brown_mud_03) · [Approaching Storm](https://polyhaven.com/a/approaching_storm)

Forest sky light · [Rainforest Trail](https://polyhaven.com/a/rainforest_trail) by Dimitrios Savva and Jarod Guest.

</details>

<details><summary><b>Faces, movement and original work</b></summary>

- [MakeHuman Community](https://static.makehumancommunity.org/about/license.html) · [system assets](https://files.makehumancommunity.org/asset_packs/makehuman_system_assets/makehuman_system_assets_cc0.zip) and [Skins 02](https://files.makehumancommunity.org/asset_packs/skins02/skins02_cc0.zip) · CC0. Bodies, skin, eyes, teeth, lashes, footwear and expressions. Skin detail by Mindfront. Other individual contributors unconfirmed.
- [Mesh2Motion contributors](https://github.com/Mesh2Motion/mesh2motion-app/tree/342da14) · CC0 1.0 animation assets. Walk, walk backwards, strafe left and right, hit chest, hit head, idle hurt, death A, jog, kick breach and idle sword. Retargeted and adjusted for the game.

**THE SEVENTH FATHOM originals · Swapnil Ghosh and the development tools below · all rights reserved**<br>
Some names are grouped to leave discoveries in the game.

- The Wayfarer in three levels of detail, other ships and distant silhouettes, deck fittings, sails, wake, spray, rigging, weather masks and hull finishes.
- Port Solace, harbour skyline, stalls, small boats, palms, fronds, baked grain, blocks, paving, walls, quay masks and market goods.
- The cove, jungle, trail, roots, camps, lookout, temple, greenery, urns, reliefs, bell and rope, stonework, stairs and small relics.
- Captain and first-person arms, townsfolk, crew, guardians and rivals. Hair, skin finishes, cloth, pendant, compass, cutlasses, sheath, saw and rope coil. Original combat and character gestures.
- Paper, ink, handwriting layouts, boot prints, drag marks, moss and drip masks, sea life, interface paintings, icon, game captures and trailer.
- Synthesised bells, hums, timber, sand steps, surf, jungle, gate, drips, wind, water, lamp and object sounds. Escape cue and early audio studies.

</details>

<details><summary><b>Letterpress, film and workshop</b></summary>

**Type · SIL Open Font License 1.1**

- [IM Fell English](https://github.com/google/fonts/tree/main/ofl/imfellenglish) — Igino Marini
- [Alegreya Sans Medium and Medium Italic](https://github.com/google/fonts/tree/main/ofl/alegreyasans) — Juan Pablo del Peral, Huerta Tipográfica
- [Caveat](https://github.com/google/fonts/tree/main/ofl/caveat) — Impallari Type

**Film and narration**<br>
Swapnil Ghosh made the paintings and 17 film clips using [Google Gemini and Flow](https://labs.google/fx/tools/flow) under Google’s terms. Narration made with elevenlabs.io · **Morgana** under [ElevenLabs](https://elevenlabs.io/) terms.

**Tools and libraries**

- [Godot Engine 4.8](https://godotengine.org/license/) — Godot contributors · MIT
- [Dialogue Manager 4.3.0](https://github.com/nathanhoad/godot_dialogue_manager) — Nathan Hoad and contributors · MIT
- [Blender](https://www.blender.org/about/license/) — Blender Foundation and contributors · GPL
- [MPFB 2.0.18](https://extensions.blender.org/add-ons/mpfb/) — MakeHuman Community · GPL 3
- [FFmpeg](https://ffmpeg.org/legal.html) — FFmpeg developers · LGPL or GPL depending on build
- [Python](https://www.python.org/psf/license/) — Python Software Foundation · PSF licence
- [Pillow](https://python-pillow.org/) — Pillow contributors · MIT-CMU
- [Whisper base.en](https://huggingface.co/openai/whisper-base.en) — OpenAI · Apache 2.0 model card, timing checks
- [Claude Code](https://claude.com/product/claude-code) — Anthropic · service terms
- [Codex](https://openai.com/codex/) — OpenAI · service terms

</details>

**Free to play.** Swapnil Ghosh reserves the rights to the game’s original code, art and story. Ask before reusing them. Third-party works retain their own licences.

<p align="center"><img src="images/rule.png" width="240" alt="A gilded printer’s ornament"></p>
<p align="center"><em>The bell is still. Something below is counting.</em></p>
<p align="center"><strong>A game by Swapnil Ghosh</strong></p>
