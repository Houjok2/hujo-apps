# Hujo Engine 4

Version 4 of the Hujo 3D game engine. Make 3D games from a few lines of script, right in your browser.

Part of [Hujo Apps](../../README.md) by Houjok Studios.

![Hujo Engine: Made for AI](https://img.shields.io/badge/Hujo_Engine-Made_for_AI-2ee59d)

**Made for AI.** Games are short Hujo Game Script files that any AI can write, the built-in AI guide can be copied into any AI chat to teach it the language, and AI apps like Claude Code, Codex and Antigravity can connect and build games themselves (see [Connect an AI app](#connect-an-ai-app-mcp)).

![Hujo Engine 4 with the Sunlit Forest starter game](../../images/screenshots/hujo-engine-4.jpg)

## Features

- Games are short, readable **Hujo Game Script** files that you, or any AI, can write
- Built-in lighting, physics, enemies and sound
- **Coach** that checks your script and suggests fixes
- **AI guide** to help you write games
- **Connect AI**: Claude Code, Codex or Antigravity can build and play-test games in the engine through MCP (see [Connect an AI app](#connect-an-ai-app-mcp))
- **Games**, **Library**, **Model** and **Land** tabs for starting games and building your world
- Export toward Unity, Unreal, Godot and Roblox
- Picture quality settings, from High to Low (fast)

**Engine 4** builds on Engine 3, with everything above plus further improvements. The next version is [Engine 5](../hujo-engine-5/).


## Run it

**Online:** [open Hujo Engine 4 in your browser](https://houjok2.github.io/hujo-apps/engine/hujo-engine-4/). Nothing to download.

**On your computer:**

1. [Download Hujo Apps](https://github.com/Houjok2/hujo-apps/archive/refs/heads/main.zip) and unzip it.
2. In the unzipped `hujo-apps-main` folder, open `engine/hujo-engine-4` and double-click `index.html`. It opens in your browser.

Step-by-step help for Mac and Windows: [Download and run](../../README.md#download-and-run).

## Connect an AI app (MCP)

The **Connect AI** tab links an AI app on your computer to the engine through MCP. Claude Code, Codex and Antigravity are set up for you.

Your AI app gets 11 tools: read the guide, read and edit the script, check it, list objects, take a screenshot, play, stop, load starter games and get modeling help. You watch the game change in your browser while it works.

You need [Node.js](https://nodejs.org) 18 or newer.

1. Open the engine, go to the **Connect AI** tab, and click **Download hujo-mcp.mjs**. Save it in this folder, next to `index.html`. (The tab can also download a copy of the engine page, if you'd rather keep the two files somewhere else.)
2. Add the server to your AI app, using the full path to `hujo-mcp.mjs`. For Claude Code:

   ```bash
   claude mcp add hujo -- node /full/path/to/hujo-mcp.mjs
   ```

   The Connect AI tab shows the setup for Codex and Antigravity too.
3. Your AI app starts the server. Open `http://localhost:7777` in your browser and keep that tab open while the AI works. The status bar shows **AI linked** when it's connected.

To use a different port, set `HUJO_PORT` in the server's environment, then open that port in your browser instead.

## Works only inside Claude

Hujo Engine 4 was built in Claude. These features need the Claude app:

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
