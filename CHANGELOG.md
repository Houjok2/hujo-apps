# Update log

Every change to the Hujo apps is listed here, newest first. Updates come out at least once a week.

Each entry has a date and a section for every app that changed. Inside each app section, changes are grouped as **Added** (new features), **Changed** (works differently now), **Fixed** (bugs squashed) and **Removed** (taken out).

<!--
HOW TO ADD AN ENTRY
1. Copy the template below and paste it under "Unreleased".
2. Keep only the apps and groups that changed.
3. When you publish, rename "Unreleased" to the date (YYYY-MM-DD)
   and start a new empty "Unreleased" section above it.

### Hujo Cut
#### Added
- Something new.
#### Fixed
- A bug that was fixed.
-->

## Unreleased

### All apps
#### Changed
- New name and logo: the apps are now **Hujo Apps** from **Houjok Studio**, with the H logo. Every app, engine, README, icon and screenshot uses the new name, and the repo and website moved to `hujo-apps`.
- Files and settings saved by earlier versions still open.
#### Removed
- The trailers, for now. They will come back once they are remade with the new name.

### Hujo Engine 7.1
#### Added
- Hujo Engine 7.1, the newest engine, in `engine/hujo-engine-7.1`.
- Mechanics, each in one line of script: rides (car, truck, kart, bike, horse, hoverboard, boat, plane and helicopter), levers, buttons, pressure plates, trigger zones, carry and throw, ladders, talking characters, items, weapons (sword, blaster, rifle, shotgun, rocket launcher and bow), breakables, variables, rules, custom keys and races. Exported HTML games keep them.
- Mechanics Playground starter game that shows all of them.
- MK2 upscaling tracks moving people and objects with motion vectors and is on Auto by default. Screen-space indirect light, softer shadows, and Settings controls for both.

### Hujo Engine 5, 6 and 7
#### Added
- Hujo Engine 5: graphics presets, time of day, weather, Hujoanize 2.0 characters, Hujo Cinematics cutscenes (new Cine tab), film-style effects and The Forgotten Valley starter game.
- Hujo Engine 6: Hujoanize 3 people with real faces, MK1 upscaling, weather patterns with wet ground and cold breath, and multi-camera cutscenes.
- Hujo Engine 7, the newest engine: MK2 upscaling, the Reference Forest starter game, clothes that follow the body, strand hair, Animation Studio and Roblox place and model export.
- Each engine has its own folder, README and screenshot. In these engines the AI tab is called **Claude**: inside the Claude app it can write games for you, and it links AI apps through MCP anywhere.
- Comparison pictures in `images/compare/`: the same forest and the same person in Engines 4 to 7. The main README shows them.

### Trailers
#### Added
- Two vertical trailers in the new `trailers/` folder: "Engine 1 vs 2 vs 3" and a Hujo Cut trailer. Both were made with the Hujo apps. The main README shows them.
- A Hujo Sound trailer: one song that switches between trap, orchestra, lo-fi and 8-bit, plus a 3D beat grid made in Hujo 4D.

### Hujo 4D
#### Fixed
- Render settings: Tone "None (raw)" now really renders with no tone mapping. Before, it fell back to the Film look.

## 2026-12-13 — First release

The first public release of the Hujo apps.

The main README shows the Houjok Studios logo and a screenshot of each app, and every app's README has its own screenshot.

### Hujo Photo
#### Added
- Layered photo editor: layers and masks, selections, painting tools, adjustments and filters, text, and image export.
#### Fixed
- Saving now works outside Claude. In a normal browser tab, saving downloads your file, and if the browser blocks the download, your work stays autosaved in the browser.
#### Changed
- New name: **Hujo Photo** (it used to be called Houjok Studio). Houjok Studios is now the name of the company behind all the apps. Projects saved under the old name still open.

### Hujo Cut
#### Added
- Multi-track video editor with source and program monitors, effects, transitions, color tools with scopes, an audio mixer, titles and edit templates.
- 3D Studio for 3D titles, cloners, materials and camera moves.
- Sample project with ten AI-made demo clips.
#### Changed
- Credits now say Houjok Studios, the company name.

### Hujo Sound
#### Added
- Music maker with quick beat, keys, orchestra and choir modes, voice to beat, and Hujo Sound Pro (timeline, piano roll, drummer, mixer and effects).
- Export to WAV, MP3, stems and MIDI.

### Hujo 4D
#### Added
- 3D studio with shapes, splines, Extrude, Lathe, Sweep, Loft, Boolean and Symmetry, deformers, a Cloner, materials, lights, cameras, keyframe animation and rigid body physics.
- Render pictures and videos; export GLB, OBJ and STL.

### Hujo Engine 1
#### Added
- Light 3D game engine in a web page: games are short Hujo Game Script files, with lighting, physics, enemies, sound, a Coach and an AI guide.
#### Removed
- The Claude tab. To have an AI write a game, copy the AI guide into any AI chat, then paste the script it writes into the Script tab.

### Hujo Engine 2
#### Added
- Animate tab, Settings, and a console that shows problems in your script.
- Starter games, including Day One and Village Story.
#### Removed
- The Claude tab. To have an AI write a game, copy the AI guide into any AI chat, then paste the script it writes into the Script tab.

### Hujo Engine 3
#### Added
- Hujoanize character maker.
- Connect AI: Claude Code, Codex or Antigravity can drive the engine through MCP. The tab downloads the small bridge program (`hujo-mcp.mjs`, needs Node 18 or newer) and shows the setup for each app.
- Forest Festival starter game.
#### Removed
- Asking Claude to write or improve a game from inside the page. AI apps now connect through MCP from the Connect AI tab instead.
#### Fixed
- On a normal desktop window, the status bar sat in an extra column at the bottom right and left an empty strip down the side. It now runs along the bottom.

### Hujo Engine 4
#### Added
- Newest engine in this repo, built on Hujo Engine 3 with further improvements.
- Connect AI: Claude Code, Codex or Antigravity can drive the engine through MCP. The tab downloads the small bridge program (`hujo-mcp.mjs`, needs Node 18 or newer) and shows the setup for each app.
#### Removed
- Asking Claude to write or improve a game from inside the page. AI apps now connect through MCP from the Connect AI tab instead.
#### Fixed
- An error in the 3D view on every page load, which happened when the first frames were drawn before the scene's sun light was ready.
