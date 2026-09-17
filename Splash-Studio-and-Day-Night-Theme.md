# Splash Studio & Day / Night Theme Engine

> Design branded startup screens and leverage the ecosystem-wide Day & Night theme engine with native Windows title bar synchronization.

---

## 🚀 Integrated Splash Studio (Tab 6)

The **Splash Studio** workbench allows developers to create beautiful, branded startup screens that mask web application initialization, asset preloading, and runtime hydration.

```
┌──────────────────────────────────────┬──────────────────────────────────────┐
│       Configuration Controls         │         Live Visual Preview          │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ Mode: Branded Logo vs Artwork Fitter │ Real-time interactive mockup         │
│ Logo Scale Slider (15% - 65%)        │ Live spinner/progress bar simulation │
│ Typography & Tagline inputs          │ 6 Curated gradient themes            │
│ Startup Indicator Style              │ 1-Click "Apply to Project"           │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

### 1. Branded Logo Mode
* **Logo Scale Slider**: Adjust brand mark sizing dynamically from 15% to 65% of viewport width.
* **Custom Typography**: Define Title font size, bold accents, and custom subtitle / tagline text.
* **Curated Gradient Presets**: 6 high-contrast gradient themes tailored for modern dark desktop interfaces:
  1. *WildCat Obsidian* (Deep charcoal and slate)
  2. *Midnight Cyber* (Electric cyan & indigo)
  3. *Crimson Ember* (Vibrant red & dark mahogany)
  4. *Emerald Matrix* (Neon emerald & deep pine)
  5. *Royal Violet* (Amethyst purple & midnight blue)
  6. *Minimal Dark* (Pure neutral black & dark gray)
* **Startup Indicators**:
  * **Animated Progress Bar**: Smooth horizontal linear gradient bar.
  * **Spinning Ring**: High-speed CSS3 accent spinner.
  * **Pulsing Dots**: Subtle 3-dot rhythm indicator.
  * **Minimal**: Clean logo fade without busy loading animations.

### 2. Artwork Fitter Mode
Designed for games, concept art, and high-resolution splash banners:
* **Fit Modes**: `Cover` (edge-to-edge crop), `Contain` (full banner with matte background), `Stretch` (fill).
* **Matte Color Picker**: Hex selector to match letterbox borders to your artwork's dominant color.

---

## ☀️ Day / Night Theme Engine (v1.5.6)

WebToApp Studio Pro features a responsive **Day & Night (Light / Dark) mode engine** that maintains aesthetic harmony across the Desktop Studio, the Documentation Portal, and the Official Website.

### 1. One-Click Header Toggle
* Located in the top-right header action bar (☀️ / 🌙).
* Instantly flips between high-contrast daylight slate/white palettes and signature dark charcoal glassmorphism.
* **Developer Contrast Protection**: Crucial developer zones—such as the **Live Build Terminal** and simulated **Game Canvas**—remain comfortably dark for code readability and asset inspection.

### 2. Native Windows 10/11 Title Bar Synchronization
Standard web wrappers only change the HTML background, leaving a jarring white title bar on a dark app (or vice versa). 

WebToApp Studio Pro integrates with the **Windows Desktop Window Manager (DWM)** via native P/Invoke:
```csharp
[DllImport("dwmapi.dll", PreserveSig = true)]
public static extern int DwmSetWindowAttribute(
    IntPtr hwnd, 
    int attr, 
    ref int attrValue, 
    int attrSize);

// DWMWA_USE_IMMERSIVE_DARK_MODE = 20 (Windows 10 20H1+ & Windows 11)
int useDarkMode = isDark ? 1 : 0;
DwmSetWindowAttribute(Handle, 20, ref useDarkMode, sizeof(int));
```
When toggled, the native operating system window chrome, caption buttons, and title text dynamically synchronize in real-time.

### 3. Zero-FOUC (Flash of Unstyled Content) Initialization
An inline execution script placed in the document `<head>` evaluates stored preferences and system settings prior to initial DOM rendering:
```javascript
(function() {
    try {
        var theme = localStorage.getItem('webtoexe_studio_theme') || 
            (window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark');
        if (theme === 'light') document.documentElement.setAttribute('data-theme', 'light');
    } catch(e) {}
})();
```
This guarantees an instantaneous, flicker-free launch on every session.

---

## 🛠️ Unified Tools Dropdown & Creative Suite Hub (v1.5.7)

Starting in **v1.5.7**, the top navigation header consolidates all creative studios and generators under a single unified **Tools ▾** dropdown:

```
[ 🛠️ Tools ▾ ]
┌────────────────────────────────────────────────────────┐
│ CREATIVE UTILITIES & STUDIOS                           │
├────────────────────────────────────────────────────────┤
│ 🎨  Icon Studio                                        │
│     Multi-platform icon rasterizer & generator         │
├────────────────────────────────────────────────────────┤
│ 🌅  Splash Studio                                      │
│     Retina 960×640 startup splash builder & previewer  │
├────────────────────────────────────────────────────────┤
│ 📱  PWA Studio                                         │
│     Progressive Web App & service worker workbench     │
├────────────────────────────────────────────────────────┤
│ COMING SOON                                            │
├────────────────────────────────────────────────────────┤
│ 🔌  WordPress Companion Studio               [ v1.6 ]  │
│     Bridge plugin builder for native site integration  │
└────────────────────────────────────────────────────────┘
```

### Benefits & Workflow Advantages
1. **Compact Navigation**: Frees up horizontal screen real-estate on laptops and scaled displays (125%–150% DPI).
2. **Elevated Discoverability**: Gives **Splash Studio** and **PWA Studio** prominent, 1-click access from anywhere in the application.
3. **Roadmap Architecture**: Prepares the workspace for the upcoming **WordPress Companion Studio (Milestone 5.2 / v1.6.0)**.

