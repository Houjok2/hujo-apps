# Hujo 4D

A simple 3D studio that runs in your browser: model, animate, simulate and render.

Part of [Hujo Apps](../../README.md) by Houjok Studios.

![Hujo 4D with the Movie cutscene starter scene and its camera shots on the timeline](../../images/screenshots/hujo-4d.jpg)

## Features

- Model with shapes and splines: Extrude, Lathe, Sweep, Loft, Subdivide, Boolean and Symmetry
- Bend, twist and other deformers
- Cloner with effectors for motion-graphics layouts
- Materials, lights and cameras
- Keyframe animation on a timeline
- Rigid body physics
- 3D text
- Render pictures and videos
- Export GLB, OBJ and STL
- Simple and Full modes

## Run it

**Online:** [open Hujo 4D in your browser](https://houjok2.github.io/hujo-apps/apps/hujo-4d/). Nothing to download.

**On your computer:**

1. [Download Hujo Apps](https://github.com/Houjok2/hujo-apps/archive/refs/heads/main.zip) and unzip it.
2. In the unzipped `hujo-apps-main` folder, open `apps/hujo-4d` and double-click `index.html`. It opens in your browser.

3D text needs one extra step: see [If something doesn't load](../../README.md#if-something-doesnt-load).

Step-by-step help for Mac and Windows: [Download and run](../../README.md#download-and-run).

## Works only inside Claude

Hujo 4D was built in Claude. These features need the Claude app:

- **Cloud save** of your scenes to your Claude account
- Native save dialogs. Outside Claude, exports use your browser's normal download and your settings stay on this device.

Everything else works in any modern browser.

## Needs the internet for

- Nothing. Hujo 4D bundles everything it needs in `lib/` and `fonts/`, so it works offline once you have the files.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `lib/three-bundle.js` | three.js 3D library and add-ons (MIT) |
| `lib/cannon.min.js` | cannon.js physics (MIT) |
| `fonts/` | 3D text fonts (MgOpen font license) |
| `icon/` | App icons |
| `THIRD_PARTY_NOTICES.md` | Licenses for the bundled libraries and fonts |

The paths in `THIRD_PARTY_NOTICES.md` start with `dist/`, from how the app was built. In this repo, those files are in `lib/` and `fonts/`.

## License

MIT, like the rest of Hujo Apps. See the [LICENSE](../../LICENSE) and [third-party notices](../../THIRD_PARTY_NOTICES.md).

Changes to this app are listed in the [update log](../../CHANGELOG.md).
