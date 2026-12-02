<div align="center">

<p>
  <a href="README.md">
    <img src="https://img.shields.io/badge/Language-English%20(Current)-ff8fb3?style=for-the-badge" alt="English">
  </a>
  <a href="README.ru.md">
    <img src="https://img.shields.io/badge/Язык-Русский%20(README.ru.md)-3b2238?style=for-the-badge" alt="Русский">
  </a>
</p>

# 🌸 Haruko Waits · Харуко ждёт

**A 3D first-person psychological anime adventure running natively in the browser**  
*Cozy pastel-pink apartment meets surreal psychological thriller — built procedurally in Three.js, WebGL 2, Rapier3D WASM & Web Audio*

<p>
  <a href="https://github.com/deqwreew-oss/haruko-waits/releases/latest">
    <img src="https://img.shields.io/badge/Download_Latest-Haruko--Zhdet.html_(v1.0.1)-ff6fa5?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest Release">
  </a>
  <img src="https://img.shields.io/badge/Engine-Three.js_+_WebGL_2-a855f7?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js WebGL 2">
  <img src="https://img.shields.io/badge/Physics-Rapier3D_WASM-c084fc?style=for-the-badge" alt="Rapier3D WASM">
  <img src="https://img.shields.io/badge/Localization-RU_%7C_EN_(Text_+_448_Voices)-f472b6?style=for-the-badge" alt="RU and EN Localization">
  <a href="https://github.com/deqwreew-oss/haruko-waits/stargazers">
    <img src="https://img.shields.io/github/stars/deqwreew-oss/haruko-waits?style=for-the-badge&color=ffb3c9&labelColor=3b2238" alt="GitHub Stars">
  </a>
</p>

<img src="docs/screenshots/hero-menu.jpg" alt="Haruko Waits — Live 3D Sunset Main Menu" width="100%">

<p>
  <sub>
    <a href="#-download-standalone-game">Download</a> ·
    <a href="#-in-game-renders">Renders</a> ·
    <a href="#-features--highlights">Features</a> ·
    <a href="#-about-the-code--bundle-transparency">Code Transparency</a> ·
    <a href="#-run-locally">Run Locally</a> ·
    <a href="#-credits--attribution">Credits</a>
  </sub>
</p>

</div>

---

## 📦 Download Standalone Game

> [!TIP]
> **Zero setup, 100% offline:** Download the single self-contained **`Haruko-Zhdet.html`** (`~181.75 MB`) from GitHub Releases and double-click it in any modern WebGL 2 browser (Chrome, Edge, Firefox). No internet connection or local server required.

- **[Download Latest Release (`v1.0.1`) — `Haruko-Zhdet.html`](https://github.com/deqwreew-oss/haruko-waits/releases/latest)** *(includes 4K WebGL 2 FPS optimizations, wall-occlusion fix, RU/EN dual voiceover, fixed outfit & hair physics)*

*(This repository stores the unpacked build and all 481 individual assets — every single file is under 40 MB.)*

---

## 🎨 In-Game Renders

*All screenshots below are real-time 1280×720 captures straight from the game on the **Max** graphics preset.*

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-day.jpg" alt="Chapter 1 — Cozy Pastel Living Room and Haruko" width="100%"><br>
      <sub><b>Chapter 1 · Cozy Living Room & Haruko</b> — sunlit pastel apartment, retro CRT console & fixed <code>home_fixed</code> outfit</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-horror.jpg" alt="Psychological Horror and Glitch Window Contrast" width="100%"><br>
      <sub><b>The Shift · Horror & Glitch Windows</b> — cozy domestic warmth collapsing into a psychological thriller</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/bedroom.jpg" alt="Haruko's Pastel Bedroom and Window Vista" width="100%"><br>
      <sub><b>Haruko's Bedroom</b> — vanity mirror, corkboard notes, patchwork quilt & scenic neighborhood window vista</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/corridor.jpg" alt="Chapter 5 — The Endless Corridor" width="100%"><br>
      <sub><b>Chapter 5 · The Endless Corridor</b> — liminal perspective with baked global illumination and subtle anomalies</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dreamcore.jpg" alt="Surreal Dreamcore Finale World" width="100%"><br>
  <sub><b>Dreamcore · The Final Save</b> — floating apartment fragments, sakura archway, CRT core & frozen 17:40 clock</sub>
</p>

---

## ✨ Features & Highlights

| Area | What's Inside |
| :--- | :--- |
| **🎨 Graphics & 4K Performance** | Crisp **Max** preset by default (`pixelRatio: 2`, `4096/1024` shadows, `4× MSAA`, `5`-mip bloom, `14`-sample SSAO) plus **High**, **Medium**, **Low**, a **Render Scale** slider (`50%–100%`), and an optional **FPS Counter**. Includes WebGL 2 `resolveStencilBuffer: false` fix, merged AO/outline final pass, `R8` AO/mask targets, smart shadow scheduling, and closed-door bathroom mirror culling (`19 → 120+ FPS` at 4K Max via PR #1). |
| **🌍 Full RU / EN Localization** | Instant live **RU \| EN** switching right from the Main Menu, Pause Menu, or Settings — translates 100% of UI, chapters, subtitles, notes, inventory, 2D visual-novel scenes, and even in-world 3D procedural posters and wall text. |
| **🎙️ Dual Voice Acting (448 Lines)** | All **224 original Russian lines** + **224 English lines** (synthesized via Fish Audio `s2.1-pro-free` preserving emotion tags) bundled together with lazy MP3 decoding (zero startup stall), an in-game voice switcher (`Auto / Russian / English`), 3D in-room acoustics, and dual-language lip-sync. |
| **👗 Character Polish & Physics** | Non-destructive `home_fixed` white shirt fit with 8 transferred arm corrective morph targets, framerate-independent critically-damped hair physics (identical smooth motion across 30–240+ FPS with zero wind-tunnel blowback), and exact slab-midplane wall/closed-door interaction occlusion so objects never highlight through walls. |
| **🎵 Procedural Worlds & Audio** | Every room, piece of furniture, texture, shader, GI bounce lightmap, footstep, ambient soundscape, and adaptive soundtrack motif is generated procedurally in code. |

---

## 🔍 About the Code & Bundle Transparency

> [!NOTE]
> **Why is `src/main.js` minified?**  
> The game was originally generated and built as a single-file offline Vite production bundle (`Haruko-Zhdet.html`) containing Three.js, Rapier3D WASM, and the game engine. To publish it cleanly on GitHub under the 100 MB per-file limit, we unpacked that production bundle into `index.html`, `src/`, and `assets/`.
>
> - **Standard Vite/Rollup minification — NOT obfuscation or malware.**
> - **100% offline & zero external network calls:** the game never phones home, sends analytics, or fetches remote scripts/assets. Every model, texture, GI bake, and voice clip loads strictly from local `./assets/`.
> - **Readable patch & build tooling:** all post-build improvements (RU/EN translation dictionary, voice switcher, outfit fix, hair physics solver, wall-occlusion fix, and single-file packer) are provided as clean, readable Python source files in [`tools/`](tools/).

---

## 🚀 Run Locally (Unpacked Version)

Browsers restrict `fetch()` over `file://`, so serve the repository root over any local static HTTP server:

```bash
python -m http.server 8000
```

Then open **`http://localhost:8000`** in your browser.

---

## 🔧 Pack Standalone Offline HTML

Rebuild the single-file offline `dist/Haruko-Zhdet.html` directly from the unpacked files in this repository:

```bash
python tools/pack_singlefile.py
```

The standalone HTML file will be written to `dist/Haruko-Zhdet.html`.

---

## 📁 Repository Structure

```text
haruko-waits/
├── index.html                   # Entry point for running the unpacked web build
├── src/
│   ├── style.css                # UI styles & embedded SIL OFL fonts
│   ├── bootstrap.js             # Live RU/EN localization runtime & asset loader
│   └── main.js                  # Production Vite bundle (Three.js, Rapier3D, rooms, story, audio)
├── assets/
│   ├── bake/                    # 5 pre-baked global illumination maps (*.hkgi)
│   ├── haruko/                  # 3D character model (haruko.glb) & WebP textures
│   ├── voice/                   # 224 original Russian voice lines (*.mp3 + manifest.json)
│   └── voice_en/                # 224 English voice lines (*.mp3 + manifest.json)
├── docs/
│   └── screenshots/             # 6 real-time 3D renders captured on Max graphics
├── prompt/
│   └── MISIDEen_30k.md          # Original creation prompt (Fish Audio API key redacted)
└── tools/
    ├── pack_singlefile.py       # Repacks the repo into standalone offline Haruko-Zhdet.html
    └── patches/                 # Readable Python patch sources (i18n, EN voice, shirt, hair, occlusion)
```

---

## 📝 Creation Prompt

The original prompt used to generate the game is archived in [`prompt/MISIDEen_30k.md`](prompt/MISIDEen_30k.md) *(the Fish Audio API key has been replaced with `<YOUR_FISH_AUDIO_API_KEY>`)*.

---

## 💜 Credits & Attribution

> [!IMPORTANT]
> **3D Character Model — Kley (`@Kleymir_Art`)**  
> The base 3D character model used in this project was created by **Kley** ([@Kleymir_Art](https://x.com/Kleymir_Art) · main account: [@Kleymir_](https://x.com/Kleymir_)).  
> All rights to the 3D character model belong exclusively to the original artist. This repository is a non-commercial experimental project; if the rights holder requests removal, the model will be taken down immediately.

<p>
  <a href="https://x.com/Kleymir_Art">
    <img src="https://img.shields.io/badge/Artist_X-@Kleymir__Art-1f1726?style=for-the-badge&logo=x&logoColor=white" alt="Kley on X">
  </a>
  <a href="https://patreon.com/kleymirabal">
    <img src="https://img.shields.io/badge/Patreon-Support_Kley-ff424d?style=for-the-badge&logo=patreon&logoColor=white" alt="Kley Patreon">
  </a>
  <a href="https://kleymir.fanbox.cc">
    <img src="https://img.shields.io/badge/Fanbox-kleymir.fanbox.cc-f59e0b?style=for-the-badge" alt="Kley Fanbox">
  </a>
</p>

- **4K WebGL 2 Performance Optimization (`v1.0.1` / PR #1):** [@doldol22312](https://github.com/doldol22312)
- **Voice Synthesis:** Fish Audio (`s2.1-pro-free`)
- **Libraries & Fonts:** Three.js, Rapier3D, Web Audio API, SIL OFL Fonts (Nunito, Comfortaa, Neucha, Rubik Glitch, Press Start 2P)
- **Inspiration:** Psychological anime horror genre popularized by *MiSide* (original story, rooms, dialogue, and code)
