<div align="center">

<img src="assets/quintonjs-banner.svg" alt="QuintonJS - a pocket-sized Three.js studio" width="100%">

# QuintonJS

**The pocket-sized Three.js studio for Android.**

[![Project Status](https://img.shields.io/badge/status-concept%20%26%20prototype-7c3aed?style=for-the-badge)](../../)
[![Platform](https://img.shields.io/badge/platform-Android-a4c639?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Engine](https://img.shields.io/badge/engine-Three.js-ec4899?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org)

**Create 3D scenes, edit media, add music and voice, and ship interactive ideas — directly from your phone.**

[Features](#-the-studio) · [QJSM](#-qjsm-model-format) · [Project Workflow](#-workflow) · [Roadmap](#-roadmap)

</div>

---

> **Vision:** QuintonJS combines an easy video-editor workflow with a real Three.js scene editor, an optional HTML5 scripting mode, and portable project packages called **QJSM models**.

## 🎬 The Studio

<div align="center">

<img src="assets/feature-grid.svg" alt="QuintonJS editor features" width="100%">

</div>

<table>
<tr>
<td width="50%">

### 🧊 3D and Scene Editing

- Start with a sample model or build a scene from primitives
- Import `.gltf`, `.glb`, `.obj`, and QJSM project packages
- Move, rotate, and scale objects with touch controls
- Adjust cameras, lights, materials, shadows, fog, and animation
- Preview scenes in real time

</td>
<td width="50%">

### 🎞️ Video-Style Editing

- Multitrack timeline for 3D scenes and 2D media
- Add images, GIFs, text, music, and video clips
- Trim, split, reorder, animate, and keyframe layers
- Use chroma keys with tolerance, spill, softness, and masking
- Export a shareable QJSM project or standalone result

</td>
</tr>
<tr>
<td width="50%">

### 🧩 QJSM AI Workflow

- Ask an AI such as Claude to generate a `.qjsm` model
- Import the file and preview it instantly
- Save projects as portable, organized packages
- Continue editing an imported model without source rewriting
- Use sample projects to learn by example

</td>
<td width="50%">

### 🔊 Music and Voice

- Import music and sound effects
- Use Android's built-in English text-to-speech
- Adjust voice, speed, pitch, and volume
- Download additional voices for supported languages
- Mix dialogue, music, and sound effects on separate tracks

</td>
</tr>
<tr>
<td width="50%">

### ⚡ Offline First

- Create and edit projects without a connection
- Download bundled Three.js sources for offline use
- Keep local scenes, assets, models, and exports on-device
- Cache project libraries and voices when storage is available
- Launch in portable offline mode without mandatory cloud services

</td>
<td width="50%">

### `{ }` Advanced Mode

- Open a real HTML5 scripting environment
- Write JavaScript with Three.js directly
- Combine visual timeline edits with custom scene logic
- Run live previews and recover from scripted errors safely
- Export scripts inside the final QJSM package

</td>
</tr>
</table>

## 📦 QJSM Model Format

A **QJSM** file is a portable QuintonJS Model package. It is designed to contain a complete project, not only one 3D object.

```text
project.qjsm
├── manifest.json       Project metadata and format version
├── scene/              Three.js scene, cameras, lights, and objects
├── assets/             Models, images, GIFs, video, and fonts
├── timeline/           Tracks, clips, keyframes, and transitions
├── audio/              Music, effects, and text-to-speech settings
├── effects/            Chroma-key, masks, and visual effects
└── scripts/            Optional HTML5 and JavaScript source
```

## 🤖 AI-to-QuintonJS

Ask a compatible AI to generate a complete QuintonJS model:

```text
Create a QJSM-compatible JSON scene for QuintonJS.

Make a 12-second neon city scene with:
- a low-poly animated hover car
- a camera orbit and two moving spotlights
- light rain and reflective streets
- a 2D title at the bottom
- soft synth music and one English TTS narration
- a chroma-key-ready image plane

Return valid QJSM project data and use Three.js object groups.
```

Then import the generated package and continue editing it visually.

## 🧭 Workflow

```text
Create or Import ──> Arrange ──> Animate ──> Mix ──> Preview ──> Export
       │              │           │          │         │
  sample model     timeline    keyframes   TTS / music  Android
  AI QJSM file     2D / 3D     effects     chroma key  device preview
```

1. Create a project or import a sample, 3D model, media file, or QJSM package.
2. Place 3D objects and 2D layers in the scene.
3. Animate them on the timeline.
4. Add music, effects, subtitles, and Android text-to-speech.
5. Preview in real time and refine the result.
6. Export or share the project for use on another device.

## ⚙️ Settings

- Three.js and graphics quality
- Timeline and snapping preferences
- Android TTS voice, pitch, and playback speed
- Optional downloadable voice packs
- Offline asset and library cache
- Project storage and auto-save
- Export resolution and frame rate
- Chroma-key defaults
- Advanced scripting and safe preview options
- Material theme and accessibility preferences

## 🧱 Material Design

QuintonJS follows Android's modern Material Design principles:

- Large touch-friendly controls
- Clear editor surfaces and bottom sheets
- Familiar navigation and motion
- High-contrast previews
- Responsive layouts for phones, tablets, and large screens
- Accessible text, icons, labels, and spoken feedback

## 🗺️ Roadmap

- [ ] Android project shell and Material 3 interface
- [ ] Three.js scene canvas and touch transforms
- [ ] Basic model and media import
- [ ] Timeline, layers, and animation tracks
- [ ] QJSM manifest and package import/export
- [ ] Android TTS integration
- [ ] Music, audio mixing, and GIF support
- [ ] Chroma-key compositor
- [ ] Offline Three.js library downloads
- [ ] Advanced HTML5 scripting mode
- [ ] Sample projects and guided templates
- [ ] GitHub Actions Android build and APK release
- [ ] Tablet and foldable device layouts

## 🛠️ Development

QuintonJS is currently an early project vision and prototype. Implementation details, file specifications, and export behavior may change as the studio evolves.

```bash
git clone https://github.com/tielbirb/QuintonJS.git
cd QuintonJS
```

## 🤝 Contributing

Ideas, research, testing, documentation, and implementation contributions are welcome.
Open an issue or suggest a feature before starting a large change.

## 👤 Made by

**TielGun** · GitHub Actions-ready Android project

---

<div align="center">

**Build the scene. Shape the moment. Export the impossible.**

⭐ Star the project to follow QuintonJS.

</div>
