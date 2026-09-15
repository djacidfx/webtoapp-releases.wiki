# ðŸ§ Ubuntu Linux & Debian Packaging Guide

WebToApp Studio Pro includes a pure C# Debian packaging compiler that builds compliant `.deb` installers directly on Windows with **zero external dependencies** â€” no WSL, Docker, or Linux VMs required.

---

## Generated Packages
1. **Debian Installer (`.deb`)**:
   * Compliant Unix `ar` binary archive (`!<arch>\n`) containing `debian-binary`, `control.tar.gz`, and `data.tar.gz`.
   * Standard package install via:
     ```bash
     sudo dpkg -i myapp_1.0.0_all.deb
     sudo apt-get install -f # resolve dependencies if needed
     ```
2. **Portable AppDir (`.tar.gz`)**:
   * Self-contained directory runnable directly without root access via `./run.sh`.

---

## Desktop Integration & Security
* **Desktop Menu Integration**: Registers `/usr/share/applications/myapp.desktop` so your app appears in GNOME Dash and the Ubuntu Dock with its custom icon.
* **Ephemeral Port Server**: Internal Python HTTP server starts on an ephemeral random port with dynamic per-session UUID tokens to isolate local web traffic from other system users.
* **Dual Engine Fallback**: Uses native WebKitGTK (WebKit2GTK-4.0) with automatic fallback to Chromium kiosk mode if WebKit is unavailable.