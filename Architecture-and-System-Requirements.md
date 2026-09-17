# Architecture & System Requirements

> **Core Philosophy**: Zero Electron Bloat, Native Engine Utilization, and High-Performance Packaging.

**WebToApp Studio Pro** was architected from the ground up to solve the excessive resource consumption, slow startup times, and massive download footprints inherent to traditional web-to-desktop packaging tools like Electron and NW.js.

---

## 🏛️ Engine Architecture by Platform

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          WebToApp Studio Pro                            │
├───────────────────┬──────────────────────┬──────────────────────────────┤
│  Windows Engine   │     Linux Engine     │        Android Engine        │
│  (.exe / .msix)   │   (.deb / .tar.gz)   │      (.aab / APK / ZIP)      │
├───────────────────┼──────────────────────┼──────────────────────────────┤
│ Microsoft Edge    │ Python 3 WebKitGTK   │ AndroidX WebKit              │
│ WebView2 Chromium │ (Chromium Fallback)  │ WebViewAssetLoader           │
│ Virtual Host:     │ Local Token Server:  │ Virtual Domain:              │
│ https://app.local │ http://127.0.0.1     │ https://appassets.android... │
└───────────────────┴──────────────────────┴──────────────────────────────┘
```

### 1. Windows: Microsoft Edge WebView2 Evergreen
* **Shared Evergreen Runtime**: Instead of bundling a 130MB+ duplicate Chromium runtime inside each application, WebToApp Studio links directly against the evergreen Microsoft Edge WebView2 runtime pre-installed on Windows 10 (1809+) and Windows 11.
* **Virtual HTTPS Scheme (`https://app.local/*`)**: Native Win32 / C# WebResourceRequested filters intercept network requests and stream local encrypted or plaintext assets directly from memory or disk under a secure custom scheme.
* **Elimination of `file://` Protocol Bugs**: Modern browser features (CORS, Canvas `getImageData()`, Web Workers, ES6 Modules, IndexedDB, Web Audio API) function seamlessly without cross-origin security violations.

### 2. Linux: Native WebKitGTK & Micro-Server Pipeline
* **Zero Host Tooling Required**: Compiles Debian `.deb` and portable `.tar.gz` packages directly from Windows without requiring WSL, Docker, or Linux virtual machines.
* **WebKitGTK Integration**: Leverages system-level WebKitGTK for lightweight rendering (~12 MB RAM base), falling back gracefully to Chromium kiosk mode if WebKit is unavailable.
* **Ephemeral Localhost Token Protection**: Binds an internal micro-server to dynamic high-port loopback addresses (`127.0.0.1`), validated with a per-session cryptographic UUID token in HTTP headers to prevent other local processes from reading application assets.

### 3. Android: Modern Android 14 (API 34) & Kotlin DSL
* **AndroidX `WebViewAssetLoader`**: Serves local bundled assets securely under `https://appassets.androidplatform.net/assets/*`, strictly complying with modern Android origin isolation and Content Security Policies.
* **Hardware Acceleration**: Hardware canvas and WebGL rendering enabled by default via Android window hardware acceleration flags.
* **Mobile Enhancements**: Native `SwipeRefreshLayout` support, orientation locking (Portrait / Landscape / Sensor), status bar styling, and edge-to-edge layout options.

---

## 📊 Performance Comparison Matrix

| Metric | WebToApp Studio Pro | Electron | Tauri | NW.js |
|---|:---:|:---:|:---:|:---:|
| **Output Binary Size** | **~14 MB** | ~150 MB+ | ~10 MB | ~120 MB+ |
| **Idle Memory Consumption** | **~45 - 65 MB** | ~350 - 550 MB | ~40 - 60 MB | ~300 - 450 MB |
| **Startup / Cold Launch Time** | **< 400 ms** | 1.8 - 3.5 s | < 500 ms | 2.0 - 4.0 s |
| **Build Machine Requirements** | **Zero Setup** (.NET 8) | Node, Python, C++ Compiler | Rust Toolchain, MSVC, Cargo | Node.js, Python |
| **CORS Protocol Restrictions** | **None** (`https://app.local`) | Requires Node bypass | Custom protocol setup | Security flag bypass |
| **Multi-Platform in 1-Click** | **Yes** (Win, Linux, Android) | Requires separate CI/VMs | Requires separate CI/VMs | Platform-specific builds |
| **Built-in Icon & Splash Studio** | **Included** | None | None | None |
| **Built-in SQLite Engine** | **Included** (`window.desktopApp.db`) | Requires native node-gyp | Requires Rust backend code | Requires native node-gyp |

---

## 💻 System Requirements

### For the Studio Builder (Host Development Machine)
* **Operating System**: Windows 10 (Build 1809 or higher, 64-bit) or Windows 11 (64-bit).
* **Processor**: 1.6 GHz Intel/AMD 64-bit multi-core processor (x64 architecture).
* **RAM**: 4 GB minimum (8 GB recommended for fast parallel MultiBuild compilation).
* **Disk Space**: 250 MB free disk space for Studio installation; 2 GB recommended for build artifacts.
* **Runtime**:
  * **Standalone Edition**: Embedded runtime included. Zero installation prerequisites!
  * **Lightweight Edition**: Requires [Microsoft .NET 8.0 Desktop Runtime (x64)](https://aka.ms/dotnet/8.0/windowsdesktop-runtime-win-x64.exe).

### For Distributed End-User Applications
* **Windows Target**:
  * Windows 10 / 11 64-bit.
  * Microsoft Edge WebView2 Runtime (standard on 99%+ of modern consumer and enterprise Windows installations; automatic download prompt included if missing).
* **Linux Target**:
  * Ubuntu 20.04+, Debian 11+, Linux Mint 20+, or any modern system with `python3` and `gir1.2-webkit2-4.0` / `gir1.2-webkit2-4.1` (or Chromium/Chrome).
* **Android Target**:
  * Android 7.0 (Nougat, API 24) through Android 14+ (API 34+).
