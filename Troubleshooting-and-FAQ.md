# â“ Troubleshooting & FAQ

Frequently asked questions and troubleshooting steps for common development and packaging scenarios.

---

### Q: Do end users need Microsoft Edge installed to run Windows executables?
**A:** Windows 10 and 11 come pre-installed with the Microsoft Edge WebView2 evergreen runtime by default. If running on an older or stripped Windows edition, the application automatically detects if WebView2 is missing and prompts the user to download the official Microsoft installer.

---

### Q: How do I resolve CORS issues in local HTML5 games?
**A:** Always use local mode. WebToApp Studio Pro serves all local files through `https://app.local/*` (not `file://`), completely eliminating CORS restrictions for Canvas, Audio, WebAssembly, and ES6 module imports.

---

### Q: Can I run compiled Linux .deb packages without root access?
**A:** Installing via `dpkg -i app.deb` requires `sudo` permissions. However, WebToApp Studio also produces a companion **Portable AppDir (`.tar.gz`)** archive that any user can unpack and run with `./run.sh` without root privileges.

---

### Q: How do I submit bug reports or request new features?
**A:** Open an issue on our official GitHub issue tracker:
[Report Issue / Request Feature](https://github.com/djacidfx/webtoapp-releases/issues)