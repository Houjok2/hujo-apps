# Hujo Cut

A multi-track video editor that runs in your browser, with a 3D Studio for titles and motion graphics.

Part of [Hujo Apps](../../README.md) by Houjok Studios.

![Hujo Cut with its sample project in the monitors, project bin and timeline](../../images/screenshots/hujo-cut.jpg)

## Features

- Multi-track timeline with video and audio tracks, snapping, markers and linked selection
- Source and program monitors with in/out points, insert and overwrite
- Effects, transitions, speed changes and keyframes
- Color tools with scopes: luma waveform, RGB parade, vectorscope and histogram
- Audio track mixer and EQ
- Titles, graphics and ready-made edit templates
- **3D Studio** for 3D titles, cloners, materials and camera moves
- Background cut-out for people, using Google's MediaPipe selfie segmenter
- Original "Hujo Rush" song and beat edit
- Sample project with ten demo clips
- Export to MP4 and WebM

## Run it

**Online:** [open Hujo Cut in your browser](https://houjok2.github.io/hujo-apps/apps/hujo-cut/). Nothing to download.

**On your computer:**

1. [Download Hujo Apps](https://github.com/Houjok2/hujo-apps/archive/refs/heads/main.zip) and unzip it.
2. In the unzipped `hujo-apps-main` folder, open `apps/hujo-cut` and double-click `index.html`. It opens in your browser.

Opened this way, the sample footage uses smaller preview pictures. For full-size samples, see [If something doesn't load](../../README.md#if-something-doesnt-load).

Step-by-step help for Mac and Windows: [Download and run](../../README.md#download-and-run).

## Works only inside Claude

Hujo Cut was built in Claude. These features need the Claude app:

- **AI helpers** inside the editor
- **Install as app** (its own window) and native save dialogs. Outside Claude, exports use your browser's normal download.

Everything else works in any modern browser.

## Needs the internet for

- three.js r128 (3D Studio), the MP4/WebM muxers (export) and MediaPipe (background cut-out) load from public CDNs.
- Interface and title fonts come from Google Fonts.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `assets/mp/selfie_model.js` | MediaPipe selfie segmenter model (Apache 2.0) |
| `assets/samples/` | Demo clips for the sample project |
| `THIRD-PARTY-NOTICES.txt` | Licenses for the code, fonts and model Hujo Cut uses |

## License

MIT, like the rest of Hujo Apps. See the [LICENSE](../../LICENSE) and [third-party notices](../../THIRD_PARTY_NOTICES.md).

Changes to this app are listed in the [update log](../../CHANGELOG.md).
