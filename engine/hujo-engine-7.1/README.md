# Hujo Engine 7.1

Version 7.1 of the Hujo 3D game engine, and the newest one in this repo. Make 3D games from a few lines of script, right in your browser.

Part of [Hujo Apps](../../README.md) by Houjok Studios.

![Hujo Engine: Made for AI](https://img.shields.io/badge/Hujo_Engine-Made_for_AI-2ee59d)

**Made for AI.** Games are short Hujo Game Script files that any AI can write, the built-in AI guide can be copied into any AI chat to teach it the language, and AI apps like Claude Code, Codex and Antigravity can connect and build games themselves (see [Connect an AI app](#connect-an-ai-app-mcp)).

![Hujo Engine 7.1 with the Mechanics Playground starter game: the script on the left, and on the right its row of rides, a truck, two cars, a kart, a bike and a horse, next to a glowing race gate](../../images/screenshots/hujo-engine-7.1.jpg)

## Features

- Games are short, readable **Hujo Game Script** files that you, or any AI, can write
- Built-in lighting, physics, enemies and sound
- **Coach** that checks your script and suggests fixes
- **AI guide** to help you write games
- **Claude** tab: Claude writes games for you inside the Claude app, and the same tab links Claude Code, Codex or Antigravity through MCP (see [Connect an AI app](#connect-an-ai-app-mcp))
- **Games**, **Library**, **Model**, **Land**, **Animate** and **Cine** tabs for starting games, building your world and making cutscenes
- Export toward Unity, Unreal, Godot and Roblox
- Picture quality settings, from Cinematic to Low (fast)

**New in Engine 7.1: Mechanics.** Each one is a single line of script, and exported HTML games keep them:

- **Rides:** drive a car, truck, kart or bike, ride a horse or a hoverboard, sail a boat, and fly a plane or a helicopter. Add `ride=car` (or any other ride) to make any shape drivable, and tune its speed, steering, grip and boost
- **Things to use:** press E to pull levers and press buttons. There are also pressure plates, trigger zones, things you can carry and throw, ladders, characters who talk, and items for your inventory
- **Weapons:** sword, blaster, rifle, shotgun, rocket launcher and bow. Anything with health breaks when hit
- **Game logic:** variables shown on screen, rules that run when something becomes true or on a clock, your own keys, and races through gates with laps and times
- **Mechanics Playground** starter game: try every ride, race the karts, open the vault with a lever and a crate puzzle, talk to the guide, and break crates with a sword, rifle and rocket launcher

**Also new in 7.1:**
- Sharper MK2 upscaling that tracks moving people and objects with motion vectors, and is now on Auto by default
- Screen-space indirect light, so sunlight bounces softly off nearby surfaces
- Softer, more natural shadows
- New Settings controls for indirect light, motion vectors and MK2 sharpening

Engine 7.1 builds on [Engine 7](../hujo-engine-7/).

## Run it

**Online:** [open Hujo Engine 7.1 in your browser](https://houjok2.github.io/hujo-apps/engine/hujo-engine-7.1/). Nothing to download.

**On your computer:**

1. [Download Hujo Apps](https://github.com/Houjok2/hujo-apps/archive/refs/heads/main.zip) and unzip it.
2. In the unzipped `hujo-apps-main` folder, open `engine/hujo-engine-7.1` and double-click `index.html`. It opens in your browser.

Step-by-step help for Mac and Windows: [Download and run](../../README.md#download-and-run).

## Connect an AI app (MCP)

At the bottom of the **Claude** tab, the **Connect Claude Code, Codex or Antigravity** card links an AI app on your computer to the engine through MCP. Claude Code, Codex and Antigravity are set up for you.

Your AI app gets 11 tools: read the guide, read and edit the script, check it, list objects, take a screenshot, play, stop, load starter games and get modeling help. You watch the game change in your browser while it works.

You need [Node.js](https://nodejs.org) 18 or newer.

1. Open the engine, go to the **Claude** tab, and click **Download hujo-mcp.mjs** in that card. Save it in this folder, next to `index.html`. (The card can also download a copy of the engine page, if you'd rather keep the two files somewhere else.)
2. Add the server to your AI app, using the full path to `hujo-mcp.mjs`. For Claude Code:

   ```bash
   claude mcp add hujo -- node /full/path/to/hujo-mcp.mjs
   ```

   The card shows the setup for Codex and Antigravity too.
3. Your AI app starts the server. Open `http://localhost:7777` in your browser and keep that tab open while the AI works. The status bar shows **AI linked** when it's connected.

To use a different port, set `HUJO_PORT` in the server's environment, then open that port in your browser instead.

## Works only inside Claude

Hujo Engine 7.1 was built in Claude. These features need the Claude app:

- **Make it with Claude** in the Claude tab: describe a game and Claude writes the script. Anywhere else, the tab says Claude isn't connected. Copy the **AI guide** into any AI chat instead, or link an AI app through MCP (above).
- **My games** cloud save, which stores your games in your Claude account. Outside Claude, use **Export** to keep a copy of your game.
- Native save dialogs. Outside Claude, exports use your browser's normal download.

Everything else works in any modern browser.

## Needs the internet for

- Nothing. The engine, including three.js, is packed into the single `index.html`, so it works offline.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole engine, with three.js (MIT) built in |

## License

MIT, like the rest of Hujo Apps. See the [LICENSE](../../LICENSE) and [third-party notices](../../THIRD_PARTY_NOTICES.md).

Changes to this app are listed in the [update log](../../CHANGELOG.md).
