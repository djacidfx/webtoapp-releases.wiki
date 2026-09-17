# Local Web Frameworks & Backend APIs

> Learn how to package modern JavaScript single-page apps (React, Vue, Vite, Next.js, Nuxt, SvelteKit, Angular) and properly architect client-to-backend communication.

---

## 🚀 Packaging Modern Frontend Frameworks

WebToApp Studio Pro packages the **compiled, static production build** of your web application. 

### Preparing Framework Builds

| Framework | Command to Generate Static Build | Output Directory |
|---|---|:---:|
| **Vite / Vue 3 / React** | `npm run build` | `dist/` |
| **Create React App** | `npm run build` | `build/` |
| **Next.js (Static Export)** | Add `output: 'export'` to `next.config.js` and run `npm run build` | `out/` |
| **Nuxt 3** | `npx nuxi generate` | `.output/public/` |
| **SvelteKit** | Use `@sveltejs/adapter-static` and run `npm run build` | `build/` |
| **Angular** | `ng build --configuration production` | `dist/<project-name>/browser/` |
| **Astro** | `npm run build` | `dist/` |

### Setting Relative Base Paths
Because desktop apps load from a localized virtual origin, ensure your framework's asset paths are relative (`./`) rather than absolute (`/`):
* **Vite (`vite.config.js`)**:
  ```javascript
  export default defineConfig({
    base: './', // Ensures assets are linked relatively
  });
  ```
* **React / Next.js (`package.json` / `next.config.js`)**:
  ```json
  "homepage": "./"
  ```

---

## 🌐 Virtual HTTPS Scheme (`https://app.local/*`)

Traditional wrappers attempt to open files using the `file:///` protocol. This breaks modern web standards:
* ❌ `fetch()` and `XMLHttpRequest` fail due to CORS.
* ❌ Web Audio API throws cross-origin decoding errors on audio buffers.
* ❌ Canvas `toDataURL()` or `getImageData()` marks the canvas "tainted".
* ❌ ES6 `import` / `export` statements throw security violations.
* ❌ `localStorage` and `IndexedDB` have unpredictable sandboxing across subdirectories.

### The WebToApp Studio Pro Virtual Solution
WebToApp Studio Pro binds your local directory to a clean virtual HTTPS host:
```text
https://app.local/index.html
https://app.local/assets/index-Dk39f.js
https://app.local/assets/style-Bx99.css
```
All standard Web APIs function normally as if hosted on a live cloud domain, with offline zero-latency performance!

---

## 🔌 Backend Architecture: Client-Side vs Server-Side

A desktop webview runtime is a **client-side browser renderer**, not a server environment. It does not natively run Node.js backend processes, PHP interpreters, or Python Flask/Django servers directly inside the HTML page.

```
┌──────────────────────────────────────┐      HTTPS / WSS REST Calls     ┌───────────────────────────────────┐
│     WebToApp Desktop Application     │ ──────────────────────────────> │     Remote Backend / Cloud API    │
│  (Static HTML5 + React/Vue UI + JS)  │ <────────────────────────────── │ (Node.js, Go, Python, Supabase)   │
└──────────────────────────────────────┘                                 └───────────────────────────────────┘
```

### Recommended Architecture Patterns

1. **Decoupled Client & Cloud Backend (Recommended)**:
   * Package your compiled frontend into WebToApp Studio Pro.
   * Make standard HTTPS `fetch()` or `axios` calls to your cloud backend (AWS, Vercel, Supabase, Firebase, DigitalOcean, Laravel, or custom Node API).
   * **Security Tip**: Add your API domain (e.g., `api.example.com`) to the **Allowed External Domains** list in Tab 4 (Security) to permit traffic while keeping the application sandboxed.

2. **100% Offline Local Data with Built-in SQLite**:
   * If your app requires persistent storage, user accounts, notes, or structured data without an internet connection, use the built-in **SQLite Database Bridge** (`window.desktopApp.db`).
   * No backend server, Node runtime, or Python installation required!

3. **External Desktop Tool Integration**:
   * If your app needs to communicate with local hardware, devices, or local desktop utilities, use standard WebSockets (`ws://localhost:PORT`) or local loopback HTTP calls.
