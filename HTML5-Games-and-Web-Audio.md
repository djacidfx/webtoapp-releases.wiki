# HTML5 Games & Web Audio Engine

> Package Phaser 3, PixiJS, BabylonJS, Three.js, Godot HTML5, Construct 3, and Twine games into high-FPS standalone desktop executables with unblocked offline audio.

---

## 🎮 Supported Game Engines & Web Frameworks

WebToApp Studio Pro is engineered specifically to deliver native desktop gaming performance for web-based games:

* **Phaser 3 / Phaser 2**: 2D canvas and WebGL game development framework.
* **PixiJS**: High-performance 2D WebGL rendering engine.
* **Three.js / BabylonJS**: Full 3D WebGL and WebGPU game engines.
* **Godot Engine**: HTML5 WebAssembly (WASM) export builds.
* **Construct 3 / Construct 2**: Visual 2D game engine HTML5 exports.
* **RPG Maker MZ / MV**: HTML5 / JavaScript browser exports.
* **Twine / Ink / Ren'Py Web**: Narrative and visual novel game engines.

---

## ⚡ Hardware Acceleration & 60+ FPS Rendering

WebToApp Studio Pro enables full hardware GPU acceleration on Windows, Linux, and Android:
1. **Direct3D 11/12 & Angle Integration**: Chromium GPU rasterization handles complex sprite batches, shader pipelines, and particle systems with zero dropped frames.
2. **WebAssembly (WASM) Optimization**: Near-native computation speed for physics engines (Matter.js, Box2D, Rapier) and Godot WASM binaries.
3. **High-DPI Scaling**: Automatic device pixel ratio scaling (`window.devicePixelRatio`) guarantees sharp rendering on 4K and Retina monitors.

---

## 🔊 Unblocking Offline Web Audio API

In standard desktop web browsers (Chrome, Edge, Firefox), the **Autoplay Policy** strictly blocks sound until a user physically clicks or interacts with the DOM. In offline desktop games, this frequently causes startup music, intro cinematics, and sound effects to fail silently.

### WebToApp Studio Audio Enhancements
* **Autoplay Policy Bypassed**: Command-line switches automatically disable browser media restrictions, allowing intro music and splash audio to play on launch.
* **No `file://` Audio Tainting**: Audio files (`.ogg`, `.mp3`, `.wav`) are fetched and decoded through `https://app.local/*` virtual HTTPS, resolving cross-origin errors in `AudioContext.decodeAudioData()`.

---

## 🖥️ Window Presets & Fullscreen Kiosk Mode

In **Tab 3 (Window)**, configure the visual frame of your game:

* **Fixed Dimensions (No Resize)**: Lock your game canvas to exact design dimensions (e.g., `1280x720` or `1920x1080`) to eliminate letterboxing and viewport distortion.
* **Fullscreen Kiosk Mode**: Launches your game in borderless exclusive fullscreen mode, hiding standard OS taskbars and window borders for an arcade-style experience.
* **Custom Aspect Ratio Centering**:
  ```css
  /* Center your canvas seamlessly in the desktop window */
  body {
    margin: 0;
    padding: 0;
    background-color: #000000;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    overflow: hidden;
  }
  ```

---

## 🔒 Asset Protection & Piracy Prevention

HTML5 games are frequently targeted by asset scrapers who unzip desktop packages to steal sprites, audio tracks, and source code.

* **AES-256 Vault Encryption**: Enable in **Tab 4 (Security)**. Your game bundle is encrypted into a single scrambled binary blob. Assets are decrypted on-the-fly directly into RAM without ever touching the user's hard drive!
* **Developer Tools Disabled**: Prevents players from opening F12 inspect element, injecting cheat scripts, or viewing network assets.
