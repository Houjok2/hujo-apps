# Third-party notices

The Hujo apps are MIT-licensed (see [LICENSE](LICENSE)). They also include, or load while they run, work by other people. That work keeps its own license, listed below. If you share a copy of an app, keep these notices and license files with it.

## Bundled in this repo

| What | Used by | License | Full license text |
|---|---|---|---|
| **three.js** r147 3D library, (c) 2010-2022 three.js authors | Hujo Engine 1–7 (inside `index.html`), Hujo 4D (`lib/three-bundle.js`) | MIT | [`apps/hujo-4d/lib/THREE-LICENSE.txt`](apps/hujo-4d/lib/THREE-LICENSE.txt), and the `@license` header inside each engine's `index.html` |
| **cannon.js** 0.6.2 physics, (c) 2015 cannon.js authors | Hujo 4D (`lib/cannon.min.js`) | MIT | [`apps/hujo-4d/lib/CANNON-LICENSE.txt`](apps/hujo-4d/lib/CANNON-LICENSE.txt) |
| **Helvetiker** and **Optimer** 3D fonts, (c) 2004 MAGENTA Ltd. | Hujo 4D (`fonts/`), Hujo Cut (inside `index.html`) | MgOpen font license | [`apps/hujo-4d/fonts/MGOPEN-FONTS-LICENSE.txt`](apps/hujo-4d/fonts/MGOPEN-FONTS-LICENSE.txt) |
| **Gentilis** 3D font, (c) 2003-2008 SIL International | Hujo Cut (inside `index.html`) | SIL Open Font License 1.1 | [`apps/hujo-cut/THIRD-PARTY-NOTICES.txt`](apps/hujo-cut/THIRD-PARTY-NOTICES.txt) |
| **MediaPipe selfie segmenter** model, by Google (the MediaPipe Authors) | Hujo Cut (`assets/mp/selfie_model.js`) | Apache License 2.0 | [`apps/hujo-cut/THIRD-PARTY-NOTICES.txt`](apps/hujo-cut/THIRD-PARTY-NOTICES.txt) |

Notes:

- The MgOpen license lets you share and change the fonts, but a changed font must not be named "MgOpen", and the fonts may not be sold on their own.
- "Gentium" and "SIL" are Reserved Font Names of SIL International.
- Hujo Cut and Hujo 4D each carry their own detailed notices file: [`apps/hujo-cut/THIRD-PARTY-NOTICES.txt`](apps/hujo-cut/THIRD-PARTY-NOTICES.txt) and [`apps/hujo-4d/THIRD_PARTY_NOTICES.md`](apps/hujo-4d/THIRD_PARTY_NOTICES.md). Some paths in those files (such as `src/` and `dist/`) refer to how the apps were built before being packed into a single page.

## Loaded from the internet while an app runs (not stored in this repo)

| What | Used by | License |
|---|---|---|
| three.js r128 | Hujo Cut | MIT |
| mp4-muxer 5.1.3 and webm-muxer 5.0.3, by Vanilagy | Hujo Cut (video export) | MIT |
| MediaPipe Tasks Vision 0.10.14, by Google | Hujo Cut | Apache License 2.0 |
| lamejs 1.2.1 | Hujo Sound (MP3 export) | LGPL 3.0 |
| Fonts from Google Fonts: Inter, JetBrains Mono, Geist Mono, Unbounded, Bebas Neue, Playfair Display, Oswald, Caveat, Montserrat, Anton, Permanent Marker | Hujo Photo, Hujo Cut, Hujo Sound | SIL Open Font License 1.1 (Permanent Marker: Apache License 2.0) |

These are fetched from public CDNs (cdnjs, jsDelivr, Google Fonts, Google Cloud Storage) when the app needs them, so those features need an internet connection.

## Media

- **Hujo Cut sample clips** (`apps/hujo-cut/assets/samples/`): ten demo images used by the sample project. They were made with AI for Houjok Studios and are shared under the MIT License with the rest of the project. The people and places in them are not real.
- **Hujo 4D icons** (`apps/hujo-4d/icon/`) and the Hujo logos inside the apps are Houjok Studios' own artwork, covered by the MIT License with the rest of the project.

## Trademarks

The Houjok Studios name and logo (`images/houjok-studios-logo.png`) belong to Houjok Studios. They are not covered by the MIT License, so please don't use them to brand other projects.

Houjok Studios is an independent project and is not affiliated with, made by or endorsed by any company named in these apps or this repo. Product names such as Premiere Pro, Lumetri, Photoshop, Logic, GarageBand, Cinema 4D, Roblox, Unity, Unreal, Godot, FL Studio, Ableton Live and Claude are trademarks of their owners. They are mentioned only to describe features or file compatibility.
