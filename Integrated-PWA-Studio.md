# Integrated PWA Studio & Service Worker Generator

> Transform any web application or website into an installable, offline-capable Progressive Web App (PWA) with zero npm or Node.js build tooling.

---

## 🌐 What is PWA Studio? (Tab 10)

The **PWA Studio** workbench allows developers to configure, preview, and generate a full W3C-compliant Progressive Web App directly from the Studio interface.

```
┌──────────────────────────────────────┬──────────────────────────────────────┐
│       Configuration Controls         │         Live Device Previews         │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ App Identity (Name, Scope, Start URL)│ 📱 Mobile Phone Preview              │
│ Display Mode & Orientations          │ 💻 Desktop Window Preview            │
│ Theme Color & Background Color       │ 📶 Branded Offline Fallback Screen   │
│ Caching Engine (3 Strategies)        │ 🟢 Android Safe-Zone Squircle Overlay│
│ Offline Screen Customization         │ ⚡ 1-Click "Inject into Project"     │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

---

## 📋 W3C Web App Manifest Generator (`manifest.json`)

PWA Studio emits standard, validated W3C Web App Manifests matching modern browser installability criteria:

* **Identity**: `name`, `short_name`, `description`, `id`, `start_url`, and `scope`.
* **Display & Chrome**: `display` (`standalone`, `fullscreen`, `minimal-ui`, `browser`), `orientation` (`any`, `natural`, `portrait`, `landscape`), `theme_color`, and `background_color`.
* **Complete Icon Array**: 192×192, 512×512, Apple Touch Web Clip, and 512×512 Maskable (`purpose: "maskable"`).
* **Dual Output**: Emits both `manifest.json` and `manifest.webmanifest` for cross-server MIME-type compatibility on all static web hosts (Vercel, Netlify, Apache, Nginx, GitHub Pages).

---

## ⚡ Pure Vanilla JS Service Worker (`sw.js`)

Unlike bulky Workbox or npm bundles, WebToApp Studio Pro generates a ultra-compact (~3 KB) **pure vanilla JavaScript Service Worker** requiring zero build tools.

### 3 Caching Strategies

1. **Stale-While-Revalidate (Default)**:
   * Serves cached responses instantly while asynchronously fetching fresh versions from the network in the background.
   * Ideal for web applications with frequently updated content.

2. **Cache-First (Offline-First)**:
   * Checks the local cache first. Only makes network calls if the asset is missing from cache.
   * Ideal for documentation portals, offline books, and static HTML5 games.

3. **Network-First (Live Data with Cache Fallback)**:
   * Attempts a network fetch with a 3.5s timeout. If offline or the connection fails, falls back to the cache or offline fallback screen.
   * Ideal for real-time dashboards and financial feeds.

### Lifecycle & Cache Partitioning
* Automated cache partitioning using `appSlug-cache-vX.Y.Z`.
* Automatic pruning of outdated cache versions during the `activate` event.
* `self.skipWaiting()` on install to activate updates immediately.
* Network route exclusion for sensitive endpoints (`/api/`, `/auth/`, WebSockets).

---

## 📶 Branded Offline Fallback Screen (`offline.html`)

When internet connectivity drops in Network-First mode, the Service Worker displays a responsive, branded glassmorphic offline page:
* Shows the application's logo, app name, and customizable offline message.
* **Auto-Reconnection Detector**: Automatically detects when internet connectivity is restored via `window.addEventListener('online')` and triggers an instant reload.

---

## 🟢 Android Maskable Safe-Zone Overlay

Android adaptive icons crop app icons into various shapes (circles, squircles, rounded squares). If important logos touch the edges, they get clipped.

* PWA Studio includes a live **Android Safe-Zone Overlay Toggle** displaying an 80% circle guideline.
* Automatically scales maskable icons to 80% diameter on a solid background matching `BackgroundColor` to guarantee your logo is never clipped.

---

## 🚀 1-Click Actions

1. **Inject into Project**: Scans your local static web project folder, generates all files (`icons/`, `manifest.json`, `sw.js`, `offline.html`), and injects registration tags cleanly into `index.html` right before `</head>`.
2. **Export PWA Zip**: Bundles all files into a standalone `<AppName>_v<Version>_PWA.zip` archive with complete deployment instructions.
3. **Copy `<head>` Snippet**: Copies standard PWA HTML registration tags directly to your clipboard.
