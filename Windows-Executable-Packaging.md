# Windows Executable Packaging Guide

> Compile websites and local HTML5 folders into high-performance, native Windows executables powered by Microsoft Edge WebView2.

---

## 🚀 Key Advantages over Electron

| Feature | WebToApp Studio Pro | Traditional Electron |
|---|:---:|:---:|
| **Output Executable Footprint** | **~14 MB** | 150 MB - 250 MB |
| **Idle RAM Consumption** | **~45 - 65 MB** | 350 MB - 600 MB |
| **Startup / Launch Time** | **< 400 ms** | 1.8 s - 3.5 s |
| **Windows OS Theme Sync** | **Native DWM Integration** | Custom CSS hacks |
| **CORS Protocol Restrictions** | **None** (`https://app.local`) | Requires security flags |
| **Direct PE Resource Injection** | **Pure C# Built-in** | Requires external tools |

---

## 🌐 Virtual HTTPS Scheme (`https://app.local/*`)

Local static files packaged into desktop apps frequently fail under the `file://` protocol due to browser CORS origin blocks (affecting Canvas pixel data, Web Audio decoding, ES6 module imports, and WebAssembly).

WebToApp Studio Pro binds all local assets to a native virtual HTTPS host:
```text
https://app.local/index.html
https://app.local/assets/bundle.js
https://app.local/assets/game.wasm
```
* **100% CORS-Free Execution**: All web standard APIs (Fetch, IndexedDB, LocalStorage, Web Workers, Web Audio) function with zero security violations.
* **Persistent Sandboxed Profile**: User cookies, sessions, cache, and IndexedDB databases are stored persistently in `%LocalAppData%\<AppName>\` across app launches.

---

## 🖥️ Window Customization & Presets (Tab 3)

### 1. Sizing Presets & Sizing Modes
* **FHD 1080p** (`1920 × 1080`)
* **Standard Desktop** (`1280 × 800`)
* **Compact Laptop** (`1024 × 768`)
* **Custom Dimensions**: Enter any target Width and Height with minimum sizing guards.
* **Start Maximized by Default**: Launches maximized on modern high-resolution displays while preserving clean 1340×880 restore bounds when unmaximized.
* **Fixed vs Resizable**: Lock the window frame to exact dimensions (ideal for 2D games and fixed dashboards) or enable dynamic user resizing.

### 2. Fullscreen & Kiosk Mode
* Launches application in borderless exclusive fullscreen mode.
* Hides OS window controls and taskbar boundaries.
* Ideal for arcade cabinets, interactive retail kiosks, POS systems, and exhibition displays.

### 3. System Tray Minimization
* **Minimize to Tray**: Closing or minimizing the window sends the application to the Windows notification tray (next to the clock).
* **Tray Context Menu**: Right-clicking the tray icon shows `Open`, `Check Updates`, and `Exit`.
* **Single Click Restore**: Clicking the tray icon instantly brings the application to the foreground.

### 4. Single Instance Mutex Guard
* Prevents users from accidentally launching multiple copies of the application.
* If a second instance is triggered (e.g., via desktop shortcut or deep-link), the existing window is automatically brought to the front and focused.

### 5. Offline Detection & Auto-Reconnect Screen
* When packaging a **Live Website URL**, network dropouts automatically trigger an animated glassmorphic retry screen.
* Continuously polls for internet restoration and automatically reloads the target URL when connection returns.
