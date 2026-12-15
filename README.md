<p align="center">
  <img src="images/houjok-studios-logo.png" alt="Houjok Studios logo: a blue H above the words HOUJOK STUDIO" width="220">
</p>

# Hujo Apps

Free, open-source creative apps from **Houjok Studios**. Each one runs in a web browser. You don't install anything, and there's no account or build step.

**[Open the apps online](https://houjok2.github.io/hujo-apps/)**: nothing to download, just click an app.

Or **[download Hujo Apps](https://github.com/Houjok2/hujo-apps/archive/refs/heads/main.zip)** (free, one ZIP file) to keep them on your computer: [how to download and run them](#download-and-run).

| App | What it is | Open online | Folder |
|---|---|---|---|
| **Hujo Photo** | Layered photo editor | [Open](https://houjok2.github.io/hujo-apps/apps/hujo-photo/) | [`apps/hujo-photo`](apps/hujo-photo/) |
| **Hujo Cut** | Multi-track video editor with a 3D titles studio | [Open](https://houjok2.github.io/hujo-apps/apps/hujo-cut/) | [`apps/hujo-cut`](apps/hujo-cut/) |
| **Hujo Sound** | Music maker, from quick beats to a full studio | [Open](https://houjok2.github.io/hujo-apps/apps/hujo-sound/) | [`apps/hujo-sound`](apps/hujo-sound/) |
| **Hujo 4D** | 3D modeling, animation and physics studio | [Open](https://houjok2.github.io/hujo-apps/apps/hujo-4d/) | [`apps/hujo-4d`](apps/hujo-4d/) |
| **Hujo Engine 1** | First version of the Hujo 3D game engine | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-1/) | [`engine/hujo-engine-1`](engine/hujo-engine-1/) |
| **Hujo Engine 2** | Adds Animate, Settings, a console and starter games | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-2/) | [`engine/hujo-engine-2`](engine/hujo-engine-2/) |
| **Hujo Engine 3** | Adds Hujoanize characters and Connect AI (MCP) | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-3/) | [`engine/hujo-engine-3`](engine/hujo-engine-3/) |
| **Hujo Engine 4** | Builds on Engine 3 with further improvements | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-4/) | [`engine/hujo-engine-4`](engine/hujo-engine-4/) |
| **Hujo Engine 5** | Adds graphics presets, weather, time of day and cutscenes | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-5/) | [`engine/hujo-engine-5`](engine/hujo-engine-5/) |
| **Hujo Engine 6** | Adds Hujoanize 3 people with real faces, and MK1 upscaling | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-6/) | [`engine/hujo-engine-6`](engine/hujo-engine-6/) |
| **Hujo Engine 7** | Adds MK2 upscaling, Animation Studio and Roblox export | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-7/) | [`engine/hujo-engine-7`](engine/hujo-engine-7/) |
| **Hujo Engine 7.1** | Newest engine: Mechanics (rides, weapons, levers, ladders, races and rules) | [Open](https://houjok2.github.io/hujo-apps/engine/hujo-engine-7.1/) | [`engine/hujo-engine-7.1`](engine/hujo-engine-7.1/) |

Every folder has its own README that explains what the app does and how to run it.

## Download and run

**Quickest:** [open the apps online](https://houjok2.github.io/hujo-apps/) and click one. Nothing to download, and no extra steps.

To keep the apps on your computer, download them. You only need a web browser. Chrome or Edge on a computer works best.

**1. Download.** Click **[Download Hujo Apps](https://github.com/Houjok2/hujo-apps/archive/refs/heads/main.zip)**. It's one ZIP file, about 20 MB.
(Or click the green **Code** button at the top of this page, then **Download ZIP**.)

**2. Unzip it.**

- **Mac:** double-click the ZIP file.
- **Windows:** right-click the ZIP file, choose **Extract All**, then click **Extract**. Don't open the apps from inside the ZIP: some of them need the files next to them.

You now have a folder called `hujo-apps-main`.

**3. Open an app.** In that folder, double-click the app's `index.html`. It opens in your browser.

| App | Double-click this file |
|---|---|
| Hujo Photo | `apps/hujo-photo/index.html` |
| Hujo Cut | `apps/hujo-cut/index.html` |
| Hujo Sound | `apps/hujo-sound/index.html` |
| Hujo 4D | `apps/hujo-4d/index.html` |
| Hujo Engine 1 to 7.1 | `engine/hujo-engine-7.1/index.html` (or `hujo-engine-1` to `hujo-engine-7`) |

If it opens in a different program, right-click `index.html`, choose **Open With**, and pick your browser.

To update, download the ZIP again. New versions come out every week.

### If something doesn't load

Every app works when you double-click it. Two features need one extra step, because browsers don't let a page opened straight from your disk read the files next to it:

- **3D text in Hujo 4D**
- **Full-size sample pictures in Hujo Cut** (without this step it uses smaller previews)

For those, start a tiny web server on your computer. It uses Python.

**Mac**

1. Open **Terminal**: press ⌘ Space, type `Terminal`, press Return.
2. Type `cd ` (with a space after it), drag the `hujo-apps-main` folder onto the Terminal window, and press Return.
3. Type `python3 -m http.server 8000` and press Return. If your Mac offers to install developer tools first, click **Install**, then type the command again.
4. In your browser, go to `http://localhost:8000/apps/hujo-4d/` (or any other app folder from the table).

**Windows**

1. If you don't have Python, install it from [python.org](https://www.python.org/downloads/). In the installer, tick **Add python.exe to PATH**.
2. Open the `hujo-apps-main` folder, click the address bar at the top of the window, type `cmd` and press Enter.
3. Type `python -m http.server 8000` and press Enter.
4. In your browser, go to `http://localhost:8000/apps/hujo-4d/` (or any other app folder from the table).

Keep that window open while you use the apps, and close it when you're done.

A few features also need an internet connection, such as Hujo Cut's 3D Studio and video export. Each app's README lists them under **Needs the internet for**.

## Hujo Engine is made for AI

![Hujo Engine: Made for AI](https://img.shields.io/badge/Hujo_Engine-Made_for_AI-2ee59d)

Every version of Hujo Engine is built so an AI can make games with it:

- **Hujo Game Script**: a game is a short, plain-text script, so any AI can write it, read it and fix it.
- **AI guide**: every engine has a guide to the script language that you can copy into any AI chat.
- **Connect AI (MCP)**, in Engines 3 to 7: Claude Code, Codex or Antigravity link to the engine on your computer, then write the script, check it, play-test it and take screenshots on their own.

## What the apps can do

<table>
<tr>
<td width="50%" valign="top"><a href="apps/hujo-photo/"><img src="images/screenshots/hujo-photo.jpg" alt="Hujo Photo with its sample picture open, showing the tools, color picker and layers"></a><br><b>Hujo Photo</b>: layers and masks, painting tools, adjustment layers and filters.</td>
<td width="50%" valign="top"><a href="apps/hujo-cut/"><img src="images/screenshots/hujo-cut.jpg" alt="Hujo Cut with its sample project in the monitors, project bin and timeline"></a><br><b>Hujo Cut</b>: source and program monitors, a project bin and a multi-track timeline with titles, effects and audio.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="apps/hujo-sound/"><img src="images/screenshots/hujo-sound.jpg" alt="Hujo Sound Pro with drum, bass and keys tracks and the mixer open"></a><br><b>Hujo Sound Pro</b>: a drummer, bass player and keyboard player on a chord progression, with the mixer open.</td>
<td width="50%" valign="top"><a href="apps/hujo-4d/"><img src="images/screenshots/hujo-4d.jpg" alt="Hujo 4D with a night scene of a car on a road and a timeline split into camera shots"></a><br><b>Hujo 4D</b>: the Movie cutscene starter, a night scene cut into five camera shots on the timeline.</td>
</tr>
<tr>
<td colspan="2"><a href="engine/hujo-engine-7.1/"><img src="images/screenshots/hujo-engine-7.1.jpg" alt="Hujo Engine 7.1 with the Mechanics Playground script on the left, and on the right its row of rides, a truck, two cars, a kart, a bike and a horse, next to a glowing race gate"></a><br><b>Hujo Engine 7.1</b>: the Mechanics Playground starter game. Every ride on the right is one line of the script on the left. Engines 1 to 7 have their own screenshots in their folders.</td>
</tr>
</table>

## Compare the engines

Engines 4, 5, 6 and 7, each from the same camera.

<a href="images/compare/engines-4-to-7-forest.jpg"><img src="images/compare/engines-4-to-7-forest.jpg" alt="Four views of the same sunlit forest trail with a fallen log, one from each of Hujo Engines 4, 5, 6 and 7. Engine 4 is bright under a clear sky, Engines 5 and 6 add sun rays and haze, and Engine 7 has deeper shade and a bright sun behind the trees."></a>

**Each engine's own Sunlit Forest starter.** Engine 5's starter turns on the new cinematic look: sun rays, haze and glow. Engines 6 and 7 run the exact same script, so the difference between them is the engine: Engine 7 has deeper shade under the trees and a brighter sun.

<a href="images/compare/engines-4-to-7-people.jpg"><img src="images/compare/engines-4-to-7-people.jpg" alt="The same person, Maya, in a green hoodie in a forest, made by Hujo Engines 4, 5, 6 and 7. Engines 4 and 5 show a blocky figure, Engine 6 a sculpted face with eyelids and lips, and Engine 7 the sculpted face with hair made of strands."></a>

**One person, Maya, from the same script in every engine.** Engines 4 and 5 build the older blocky people. Engine 6 brings Hujoanize 3: one sculpted body with a real face, eyelids and lips. Engine 7 adds hair made from strand cards.

Maya's script, if you want to try it in each engine:

```
game "Meet Maya" style=forest
seed 7
sun dir=0.6,0.55,-1 power=5
forest 120 area=60
player at=0,0,10
human name=Maya at=0,0,6 hair=long:3b2a20 top=hoodie:2f7f6d shoes=boots lookat=player
```

**Newest: [Hujo Engine 7.1](engine/hujo-engine-7.1/)** adds Mechanics: cars, boats, planes and other rides, weapons, levers, ladders, races and rules, each in one line of script.

## Updates

New versions come out **at least once a week**, sometimes more often. Every change is written down in the update log:

**[CHANGELOG.md — the update log](CHANGELOG.md)**

## License

The Hujo apps are released under the [MIT License](LICENSE). You may use, copy, change and share them, including in your own projects. Keep the copyright and license notice with any copy you share.

The Houjok Studios name and logo identify the apps and are not covered by the MIT License. Please don't use them to brand your own projects.

The apps include some open-source code and fonts by other people, such as three.js, cannon.js and MediaPipe. Those keep their own licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Not affiliated

Houjok Studios is an independent project. It is not made by, affiliated with or endorsed by Adobe, Apple, Maxon, Roblox, Unity, Epic Games, Image-Line, Ableton, Google, OpenAI or Anthropic. Product names such as Premiere Pro, Photoshop, Logic, GarageBand, Cinema 4D, Roblox, Unity, Unreal, Godot, FL Studio, Ableton Live, Claude, Claude Code, Codex and Antigravity are trademarks of their owners. They are mentioned only to describe features or file compatibility.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

## For the maintainer

How to post a weekly update: [UPDATING.md](UPDATING.md).
