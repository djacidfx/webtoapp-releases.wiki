# WebToApp Studio Pro Wiki ðŸš€

Welcome to the official technical wiki for **WebToApp Studio Pro** â€” the universal web-to-native desktop and mobile application packaging suite.

Transform your **Live Websites**, **Single Page Applications (React, Vue, Svelte, Angular)**, and **Static HTML5 / Canvas Games** into production-ready software across Windows, Android, and Ubuntu Linux.

---

## ðŸ“š Table of Contents

| Section | Description |
|---|---|
| âš¡ [Quick Start Guide](Quick-Start-Guide) | Build your first standalone Windows `.exe` or Android APK in 30 seconds |
| ðŸªŸ [Windows Executable Packaging](Windows-Executable-Packaging) | WebView2 architecture, CORS-free virtual hosting, icon injection, system tray, kiosk mode |
| ðŸ“± [Android & Google Play Publishing](Android-Google-Play-Publishing) | Turnkey Gradle project, Android 14 (API 34), AssetLoader, keystores, and store submission |
| ðŸ§ [Ubuntu Linux Debian Packaging](Ubuntu-Linux-Debian-Packaging) | Pure C# Debian `.deb` builder, portable `.tar.gz`, WebKitGTK runner, ephemeral token server |
| ðŸ›¡ï¸ [Enterprise Security & Encryption](Enterprise-Security-Hardening) | AES-256 Web Asset Encryption, anti-remote debugging, domain whitelisting, password isolation |
| ðŸ”„ [1-Click Auto-Updater Guide](1-Click-Auto-Updater-Guide) | Setting up remote `version.json`, SHA-256 integrity validation, seamless background updates |
| â“ [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | Common build questions, WebView2 runtime distribution, Android signing troubleshooting |

---

## ðŸŒŸ Supported Target Platforms

### 1. Windows Executables (`.exe`)
* Powered by **Microsoft Edge WebView2** (Chromium evergreen runtime).
* Ultra-compact standalone distribution (~14 MB vs 150MB+ Electron apps).
* CORS-free virtual HTTPS host: `https://app.local/*`.
* Multi-layer PE resource `.ico` injection (16x16 to 256x256).
* Single-instance Mutex guard and System Tray minimization.

### 2. Google Play Android (`.aab` / `.apk` / Gradle ZIP)
* Turnkey **Android 14 (API 34)** Gradle project in Kotlin DSL.
* Native `WebViewAssetLoader` serving assets via `https://appassets.androidplatform.net/`.
* Android gestures: swipe pull-to-refresh (`SwipeRefreshLayout`), hardware acceleration, and orientation lock.
* Production keystore generation (Release / Custom).
* Ready to open directly in Android Studio or publish to the Google Play Console.

### 3. Ubuntu Linux Debian (`.deb` / Portable `.tar.gz`)
* Pure C# Unix `ar` and tarball archiver built on .NET 8 BCL.
* Generates standard Debian `.deb` installers on Windows with **zero external dependencies** (no WSL, Docker, or Linux VMs needed).
* Python 3 WebKitGTK runner with kiosk Chromium fallback.
* Internal ephemeral localhost web server with dynamic per-session UUID tokens.

---

## ðŸ”— Useful Links
* ðŸ“¦ [Latest Official Releases](https://github.com/djacidfx/webtoapp-releases/releases)
* ðŸ› [Issue Tracker & Feature Requests](https://github.com/djacidfx/webtoapp-releases/issues)
* â˜• [Support Wildcat Studio on Buy Me a Coffee](https://buymeacoffee.com/wildcatstudio)