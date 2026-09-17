# Icons & Visual Branding Engine

> Generate multi-platform icon suites (Windows ICO, Apple ICNS, Android mipmaps, Web favicons) and inject them directly into native binary PE headers.

---

## 🎨 The Integrated Icon Studio

WebToApp Studio Pro includes a full-featured visual **Icon Studio** accessible from **Tab 2 (Branding)** or via the top navigation icon button.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Source Image (PNG / SVG)                        │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
    ┌───────────────────────────────┼───────────────────────────────┐
    ▼                               ▼                               ▼
Windows Suite                   Apple Suite                   Android Suite
Multi-Layer .ico               Apple .icns                   mipmap-mdpi to
(16px, 32px, 48px,             (16px to 1024px)              mipmap-xxxhdpi
64px, 128px, 256px)                                          (48px to 192px)
```

---

## 🪟 Windows `.ico` Multi-Layer Generation & PE Injection

Windows Explorer requires multiple icon layers embedded inside a single `.ico` container so that icons appear crisp at all view modes (Small icons, List, Tiles, Large, Extra Large icons):

| Layer Size | Bit Depth | Typical Usage |
|---|:---:|---|
| **16 × 16** | 32-bit RGBA | Taskbar notification tray, window title bar, Explorer details list |
| **32 × 32** | 32-bit RGBA | Standard desktop shortcuts, Explorer tiles view |
| **48 × 48** | 32-bit RGBA | Control Panel, Windows Explorer medium icons |
| **64 × 64** | 32-bit RGBA | High-DPI taskbar icons, Windows Start Menu |
| **128 × 128** | 32-bit RGBA | Windows search flyout, preview pane |
| **256 × 256** | 32-bit RGBA (PNG-compressed) | Extra Large desktop icons, 4K display monitors |

### Zero-Tool PE Resource Table Injection
Most build tools require external utilities like `rcedit.exe` or `ResourceHacker.exe` (which frequently trigger antivirus false-positive alerts). 

WebToApp Studio Pro features a **pure C# PE format binary editor**:
* Injects your custom `.ico` directly into the Windows executable resource table (`RT_ICON` and `RT_GROUP_ICON`).
* Re-calculates PE section headers, checksums, and directory tables cleanly.
* Eliminates third-party injector dependencies.

---

## 📱 Android Mipmap Suite Generator

When compiling for Android or exporting an Android Studio project, Icon Studio generates the full Android adaptive and legacy icon suite:

* `res/mipmap-mdpi/ic_launcher.png` (48 × 48)
* `res/mipmap-hdpi/ic_launcher.png` (72 × 72)
* `res/mipmap-xhdpi/ic_launcher.png` (96 × 96)
* `res/mipmap-xxhdpi/ic_launcher.png` (144 × 144)
* `res/mipmap-xxxhdpi/ic_launcher.png` (192 × 192)
* `res/mipmap-anydpi-v26/ic_launcher.xml` (Adaptive Vector)

---

## ✨ Automated Fallback Icon Generator

If no custom icon is uploaded by the user:
1. WebToApp Studio Pro analyzes your **Application Name**.
2. Extracts the initial letters (e.g., "WebToApp" &rarr; "W").
3. Generates a modern, high-resolution 512×512 icon featuring:
   * Sleek radial background gradient.
   * Elegant drop shadow and inner border glow.
   * Bold modern typography.
4. Automatically exports all necessary platform formats.
