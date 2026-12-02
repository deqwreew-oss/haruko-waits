<div align="center">

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/English-ff8fb3?style=for-the-badge" alt="English"></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/Русский-3b2238?style=for-the-badge" alt="Русский"></a>
</p>

<img src="docs/banner-en.svg" alt="Haruko Waits" width="100%">

<p>
  <a href="https://github.com/deqwreew-oss/haruko-waits/releases/latest"><img src="https://img.shields.io/badge/Download-Haruko--Zhdet.html_(v1.0.1)-ff6fa5?style=for-the-badge&logo=github&logoColor=white" alt="Download v1.0.1"></a>
  <img src="https://img.shields.io/badge/Text_+_Voice-RU_%7C_EN-c084fc?style=for-the-badge" alt="RU and EN">
  <a href="https://github.com/deqwreew-oss/haruko-waits/stargazers"><img src="https://img.shields.io/github/stars/deqwreew-oss/haruko-waits?style=for-the-badge&color=ffb3c9&labelColor=3b2238" alt="Stars"></a>
</p>

<img src="docs/screenshots/hero-menu.jpg" alt="Main Menu" width="100%">

</div>

<br>

## Play

Download the single offline file **`Haruko-Zhdet.html`** (`~182 MB`) and open it in Chrome, Edge, or Firefox. No install or internet needed:

- **[Download latest release (v1.0.1)](https://github.com/deqwreew-oss/haruko-waits/releases/latest)**

<img src="docs/divider.svg" alt="" width="100%">

## Screenshots

All shots are real-time renders from the game on **Max** graphics.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-day.jpg" alt="Living room (day)" width="100%"><br>
      <sub><b>Living room (day)</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-horror.jpg" alt="Living room (horror)" width="100%"><br>
      <sub><b>Living room (horror)</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/bedroom.jpg" alt="Bedroom" width="100%"><br>
      <sub><b>Bedroom</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/corridor.jpg" alt="Corridor" width="100%"><br>
      <sub><b>Endless corridor</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dreamcore.jpg" alt="Dreamcore" width="100%"><br>
  <sub><b>Dreamcore</b></sub>
</p>

<img src="docs/divider.svg" alt="" width="100%">

## What this is

A MiSide-style 3D psychological anime game running right in the browser. All rooms, lighting, textures, shaders, story, music, and sound effects are generated procedurally in code (Three.js + WebGL 2 + Rapier3D + Web Audio). The only external inputs were the 3D character model and Fish Audio TTS.

- **Russian & English:** switch anytime in the menu. Translates all UI, subtitles, notes, 3D wall posters, and voice lines (224 RU + 224 EN with lip-sync).
- **Graphics & performance:** `Max`, `High`, `Medium`, and `Low` presets, render scale slider, FPS counter, and `v1.0.1` WebGL 2 fixes for smooth 4K play.
- **Fixes included:** fitted white shirt, stable framerate-independent hair physics, and wall occlusion so objects do not highlight through walls.

<img src="docs/divider.svg" alt="" width="100%">

## About the code in `src/`

> [!NOTE]
> `src/main.js` is the compiled Vite bundle unpacked from `Haruko-Zhdet.html` (so every file in the repo stays under GitHub's 100 MB limit). It is regular Vite minified JS, not obfuscation or malware. The game runs 100% offline with zero network calls and loads everything from `./assets/`. All post-build patch scripts and the single-file packer are plain Python in [`tools/`](tools/).

## Run or pack locally

Run the unpacked version (browsers block `fetch()` over `file://`):

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

Rebuild the single-file offline HTML (`dist/Haruko-Zhdet.html`):

```bash
python tools/pack_singlefile.py
```

The original prompt used to generate the game is in [`prompt/MISIDEen_30k.md`](prompt/MISIDEen_30k.md) (API key removed).

<img src="docs/divider.svg" alt="" width="100%">

## Credits

> [!IMPORTANT]
> **3D character model by Kley ([@Kleymir_Art](https://x.com/Kleymir_Art) / [@Kleymir_](https://x.com/Kleymir_))**  
> All rights to the 3D model belong to the original artist. This is a non-commercial project; if the artist asks to remove the model, it will be taken down right away.

<p>
  <a href="https://x.com/Kleymir_Art"><img src="https://img.shields.io/badge/X-@Kleymir__Art-24172b?style=for-the-badge&logo=x&logoColor=white" alt="Kley X"></a>
  <a href="https://patreon.com/kleymirabal"><img src="https://img.shields.io/badge/Patreon-kleymirabal-ff424d?style=for-the-badge&logo=patreon&logoColor=white" alt="Kley Patreon"></a>
  <a href="https://kleymir.fanbox.cc"><img src="https://img.shields.io/badge/Fanbox-kleymir.fanbox.cc-f59e0b?style=for-the-badge" alt="Kley Fanbox"></a>
</p>

- **4K WebGL 2 FPS optimization (`v1.0.1`, PR #1):** [@doldol22312](https://github.com/doldol22312)
- **Voice synthesis:** Fish Audio (`s2.1-pro-free`)
- **Tech:** Three.js, Rapier3D, Web Audio API, SIL OFL fonts
