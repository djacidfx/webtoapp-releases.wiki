# WordPress Companion Studio & Web Integration

> Bridge WordPress websites with native desktop applications: generate zero-dependency companion plugins, auto-detect desktop apps, inject smart download banners, and suppress browser-only chrome.

---

## 🌐 Overview & Purpose

Wrapping WordPress sites into desktop applications often introduces challenges:
- WordPress admin bars (`#wpadminbar`) and cookie consent banners (`.cookie-law-info-bar`) clutter the desktop experience.
- Web visitors on Chrome, Edge, or Safari don't know an official desktop application exists.
- The desktop app needs a standardized REST API endpoint to query the server for remote version numbers and updates.

The **WordPress Companion Studio** in WebToApp Studio Pro solves this by generating a turnkey, 100% self-contained WordPress plugin (`webtoapp-companion.zip`) directly from the Studio interface without requiring Composer, NPM, or external dependencies.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        WordPress Web Server                            │
│           WebToApp Companion Plugin (Zero-Dependency PHP)              │
├───────────────────────────────────┬────────────────────────────────────┤
│  Browser Visitor Detection        │  REST API Endpoint                 │
│  - Checks X-WebToApp-Client       │  - GET /wp-json/webtoapp/v1/version│
│  - Checks User-Agent header       │    Returns: { version, notes, url }│
├───────────────────────────────────┼────────────────────────────────────┤
│  Smart App Download Banner        │  Desktop UI Clutter Stripper       │
│  - Displays banner to browsers    │  - Hides #wpadminbar               │
│  - Dismissal cookie tracking      │  - Hides cookie consent banners    │
└───────────────────────────────────┴────────────────────────────────────┘
```

---

## 📦 Generated Plugin Features

The generated `webtoapp-companion.zip` conforms strictly to WordPress core standards and contains:

### 1. Remote App Version REST API
Exposes an authenticated or public REST endpoint:
- **Endpoint**: `GET /wp-json/webtoapp/v1/version`
- **Response**:
  ```json
  {
    "app_name": "My WordPress App",
    "version": "1.6.0",
    "download_url": "https://example.com/downloads/setup.exe",
    "release_notes": "Native Notifications, improved caching, and UI polish.",
    "updated_at": 1726700000
  }
  ```
This endpoint integrates seamlessly with WebToApp Studio Pro's **1-Click Auto-Updater** (`version.json`).

### 2. Client Detection & Desktop Header
Desktop requests sent by WebToApp Studio Pro automatically transmit:
```http
X-WebToApp-Client: WebToApp-Studio-Pro/1.6.0
```
The plugin inspects this header and user agent to distinguish desktop wrapper instances from regular web browsers.

### 3. Smart App Download Banner
For ordinary browser visitors (Chrome, Safari, Firefox, Edge):
- Injects a responsive smart banner: `<div class="webtoapp-smart-banner">...</div>`.
- Features an app logo, title, marketing slogan, and customizable call-to-action button (`.w2a-cta-btn`).
- Includes a close button that sets a dismissal cookie (`w2a_banner_dismissed`) so returning visitors aren't interrupted.

### 4. Desktop Interface Optimization (Clutter Removal)
When accessed from inside the WebToApp native runtime:
- Smart download banners are automatically hidden.
- The WordPress Admin Bar (`#wpadminbar`) is suppressed via inline CSS injection so native window chrome remains pristine.
- Redundant cookie consent dialogs (`.cookie-law-info-bar`, `.cc-window`, `#onetrust-consent-sdk`) are suppressed.

---

## 🛠️ Studio Workbench (Tab 11)

In WebToApp Studio Pro, navigate to **Tab 11 (WordPress Companion)**:

| Field | Description |
|---|---|
| **Plugin Name & Slug** | The human-readable name and directory slug for the WordPress plugin. |
| **Current App Version** | Target version reported by `/wp-json/webtoapp/v1/version` (e.g., `1.6.0`). |
| **Download URL** | Direct download link for the compiled Windows installer or package. |
| **Smart Banner Title** | Title displayed on the web banner (e.g., "Get our Official Desktop App"). |
| **CTA Button Text** | Action text on the button (e.g., "Download Free for Windows"). |
| **Banner Dismiss Days** | Days to remember visitor dismissal before displaying the banner again. |
| **Suppress Admin Bar** | Automatically hides `#wpadminbar` for users logged in via desktop wrapper. |
| **Suppress Cookie Bars** | Strips common cookie banners when running inside the desktop app. |

Click **Export WordPress Plugin (.zip)** to instantly generate `webtoapp-companion.zip` ready for installation.

---

## 🚀 WordPress Admin Installation

1. Open your WordPress Admin Dashboard (`/wp-admin`).
2. Navigate to **Plugins** → **Add New** → **Upload Plugin**.
3. Choose the exported `webtoapp-companion.zip` and click **Install Now**.
4. Click **Activate Plugin**.
5. Adjust live configuration anytime under **Settings** → **WebToApp Companion**.
   - Includes full nonce validation (`wp_verify_nonce`).
   - Capability-gated to administrators (`current_user_can('manage_options')`).
