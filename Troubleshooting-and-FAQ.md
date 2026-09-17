# Troubleshooting & Frequently Asked Questions (FAQ)

> Comprehensive solutions for common packaging scenarios, runtime questions, false positives, and cross-platform builds.

---

## ❓ Frequently Asked Questions

### Q: Do end users need to install Python or Node.js to use the generated app?
**A:** No! The Windows output executable is completely standalone and runs directly on Windows 10 and Windows 11. The Ubuntu Linux `.deb` package installs standard system libraries automatically via `apt`. The Linux portable `.tar.gz` uses the pre-installed system Python 3 with zero virtual environment setup.

### Q: Can I compile Ubuntu .deb packages directly on a Windows PC without WSL or Docker?
**A:** Yes! WebToApp Studio Pro includes a custom pure C# Unix `ar` archive writer and gzip tarball generator built directly on the .NET 8 Base Class Library (BCL). It compiles 100% compliant Debian binary packages on Windows with zero external Linux tools, WSL instances, or Docker containers.

### Q: What is the difference between the Standalone and Lightweight editions of WebToApp Studio?
* **Standalone Edition (`WebToApp-Studio-vX.X.X.zip`) [Recommended]**: Embeds the required .NET runtime components directly. Extract and run immediately on any modern Windows 10/11 64-bit computer with zero installation prompts or prerequisites.
* **Lightweight Edition (`WebToApp-Studio-vX.X.X-Lightweight.zip`)**: Ultra-compact archive (~41 MB). Requires the free [Microsoft .NET 8.0 Desktop Runtime (x64)](https://aka.ms/dotnet/8.0/windowsdesktop-runtime-win-x64.exe) installed on the host machine.

### Q: How does the built-in SQLite database work, and can I use it in my app?
**A:** WebToApp Studio includes an embedded SQLite 3 engine exposed directly to JavaScript at `window.desktopApp.db`. It supports parameterized queries, non-queries, and atomic transactions (`executeBatch`) with zero external drivers or database server installations required.

### Q: How do custom deep-links (`myapp://`) work?
**A:** When custom deep-linking is enabled in Tab 7, WebToApp registers your chosen URI scheme in Windows. Clicking links in web pages, Discord, or emails launches your application or brings the existing instance to the front, dispatching the URL directly to `window.desktopApp.onDeepLink()`.

### Q: Can I sell the applications I build with WebToApp Studio Pro?
**A:** Yes! Any applications you compile with WebToApp Studio Pro are 100% yours to sell, distribute, or license to clients royalty-free with zero recurring fees.

### Q: Does WebToApp Studio Pro support cookies and local storage?
**A:** Yes. User sessions, local storage, IndexedDB, cookies, and cache are preserved across restarts in an isolated sandboxed profile directory located in `%LocalAppData%\<AppName>\`.

### Q: How do I resolve CORS issues in local HTML5 games?
**A:** Always package using Local Mode. WebToApp Studio Pro serves all local files through `https://app.local/*` (not `file://`), completely eliminating CORS restrictions for Canvas, Audio, WebAssembly, and ES6 module imports.

### Q: Why does an antivirus engine flag newly compiled binaries, and how do I fix it?
**A:** Newly compiled executables and compressed archives lack historical download reputation with heuristic antivirus engines. Unsigned .NET self-contained loaders can occasionally receive generic heuristic tags (such as `W32.Malware.B...` from Bkav). 
* To eliminate heuristic warnings completely, sign your executable with a trusted digital certificate in **Tab 4 (Security & Signing)** or package as a Microsoft Store MSIX package (which Microsoft re-signs for free!).

---

## 🛠️ Common Troubleshooting Scenarios

### 1. "Missing WebView2 Runtime" Alert on an Older PC
* **Cause**: Microsoft Edge WebView2 is pre-installed on all Windows 11 and recent Windows 10 (1809+) updates. Stripped or older enterprise Windows 10 editions may lack the runtime.
* **Resolution**: Download and install the free Evergreen Bootstrapper from [Microsoft's Official WebView2 Download Portal](https://developer.microsoft.com/microsoft-edge/webview2/).

### 2. White Screen or 404 Error on Startup
* **Cause**: Incorrect **HTML Start File** relative path specified in Tab 1 (Source).
* **Resolution**: Verify that your root file (usually `index.html`) is directly located in the root of your selected project folder. If using a bundler (Vite, Webpack, Next.js), point the project path to the `dist/` or `out/` folder, not the project source repository.

### 3. Blank Screen on React / Vite / Vue Apps
* **Cause**: Hardcoded root-relative asset paths (e.g., `<script src="/assets/index.js">`) instead of relative paths (`<script src="./assets/index.js">`).
* **Resolution**: In `vite.config.js`, add `base: './'`. In `next.config.js`, set `output: 'export'` and `assetPrefix: './'`.

### 4. Audio Doesn't Play on Launch
* **Cause**: Standard browser autoplay restrictions.
* **Resolution**: WebToApp Studio automatically passes `--autoplay-policy=no-user-gesture-required` to WebView2. Ensure your audio assets are located inside the local project folder so they load via `https://app.local/`.

### 5. Microsoft Store AppxManifest Validation Errors
* **Cause**: Package Name contains spaces or special characters, or publisher CN does not match certificate CN.
* **Resolution**: Use an alphanumeric string for Package Name (e.g., `MyCompanyName.MyApplication`). Ensure the Publisher string matches your Microsoft Partner Center Publisher ID.

### 6. File Downloads in Packaged Online Apps
* **Behavior**: When users download files (`.zip`, `.exe`, `.deb`, etc.) inside a packaged online application, WebView2 delegates the byte stream to its native download manager.
* **Resolution in v1.5.8+**: Built-in download detection and lifecycle tracking prevent false offline network screens during download delegations. In the event of genuine offline disconnection, the "Try Again" recovery action automatically restores the user's active page rather than resetting to the root application URL.

---

## 💬 Community & Bug Reporting
* **GitHub Issue Tracker**: [Report a Bug / Request a Feature](https://github.com/djacidfx/webtoapp-releases/issues)
* **Official Website**: [https://wildcatstudio.us](https://wildcatstudio.us)
* **Creator Support**: [Buy Me a Coffee](https://buymeacoffee.com/wildcatstudio)
