# Native OS Notifications & Audio Alerts Engine

> Transform web push and HTML5 standard notifications into native Windows Action Center toasts and system tray balloons with anti-flood rate limiting, sound alerts, and cross-origin security.

---

## 🔔 Architecture Overview

Standard web browsers often throttle, block, or display inconsistent HTML5 notifications when web apps are minimized or running in background tabs. WebToApp Studio Pro intercepts the standard W3C Notification API (`new Notification(...)`) and polyfills `Notification.requestPermission()` to route alerts directly through the host Windows OS notification subsystem.

```
┌────────────────────────────────────────────────────────────────────────┐
│                   WebView2 JavaScript Client Context                   │
│         new Notification("New Order", { body: "Table 4 paid" })        │
│          window.desktopApp.notifications.sendNotification(...)         │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ window.chrome.webview.postMessage
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│               Host Notification Security & Rate Limiter                │
│      - Origin Isolation (auto-grant main domain, block iframes)        │
│      - Anti-Flood Leaky Bucket Throttler (AntiFloodThrottleMs: 500ms)  │
│      - Max Burst Limiter (MaxBurstNotifications: 5)                    │
│      - Background Notification Suppression (if configured)             │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ WinForms NotifyIcon / Action Center
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      Native Windows Subsystem                          │
│          - Windows Action Center / System Tray Balloon Toast           │
│          - Audio Alert Engine (MessageBeep / Custom Base64 WAV)        │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 💻 Developer JavaScript API

WebToApp Studio Pro offers dual-mode notification support: **Zero-Code W3C Native Interception** and the **Extended Native API**.

### 1. Zero-Code Standard W3C HTML5 API
No code modifications are required for existing web applications. WebToApp Studio Pro polyfills and overrides the browser's global `window.Notification` object:

```javascript
// Permission is automatically resolved according to Studio configuration
if (Notification.permission === "granted") {
    const notif = new Notification("Cloud Backup Complete", {
        body: "All 1,420 files were synchronized successfully.",
        icon: "https://yourdomain.com/assets/success-icon.png",
        tag: "backup-status"
    });

    notif.onclick = () => {
        window.focus();
        console.log("User activated notification!");
    };
} else {
    Notification.requestPermission().then(perm => {
        console.log("Permission status:", perm); // "granted"
    });
}
```

### 2. Extended Desktop API (`window.desktopApp.notifications`)
For native-specific control, applications can leverage the explicit host bridge:

```javascript
// Send explicit notification with sound overrides
await window.desktopApp.notifications.sendNotification({
    title: "Critical Server Alert",
    body: "CPU load exceeded 95% on primary database node.",
    playSound: true,
    soundType: "warning", // "default", "info", "warning", "error"
    badgeNumber: 1
});
```

---

## 🛡️ Anti-Flood & Security Guard

Unregulated notifications can crash host processes, freeze user sessions, or serve as vector for phishing through embedded untrusted iframes. WebToApp Studio Pro enforces strict hardware and user-experience protections:

### 1. Cross-Origin Iframe Defense
Untrusted 3rd-party widgets, ads, or embedded iframes cannot trigger system notifications. The bridge script validates context execution:
- Primary domain: Automatically granted if `AutoGrantPermission` is enabled.
- Cross-origin / embedded iframes (`window.self !== window.top`): Blocked and permission denied.

### 2. Anti-Flood Throttling (Leaky Bucket)
- **Minimum Throttle Interval (`AntiFloodThrottleMs`)**: Configurable rate limit (e.g., 500 ms minimum spacing) prevents cascading notifications during batch updates or loop bugs.
- **Max Burst Limit (`MaxBurstNotifications`)**: Caps the maximum number of unread alerts queued within a short burst window (default: 5), gracefully dropping or spooling excess notifications.

### 3. Native Audio Synthesis
- **System Beep**: Hardware-accelerated Win32 `MessageBeep` for crisp, low-latency audio cues.
- **Custom Audio Alerts**: Embed custom `.wav` sound effects directly into the application bundle (via Base64) with configurable playback volume.

---

## ⚙️ Studio Configuration (Tab 10)

In WebToApp Studio Pro, configure native notifications under **Tab 10 (Notifications)**:

| Setting | Type | Description |
|---|---|---|
| **Enable Native Notifications** | Boolean | Injects the notification bridge and registers host tray listeners. |
| **Auto-Grant Permission** | Boolean | Automatically returns `"granted"` to `Notification.requestPermission()`. |
| **Play Sound on Alert** | Boolean | Triggers native audio feedback when notifications display. |
| **Custom Sound Alert** | File (.wav) | Packages an embedded custom sound file into the application executable. |
| **Throttle Interval (ms)** | Number | Minimum interval (default: 500ms) between consecutive notifications. |
| **Max Burst Alerts** | Number | Maximum allowed notifications in a rapid burst sequence (default: 5). |
| **Block Background Spam** | Boolean | Suppresses non-critical notifications when app is minimized or hidden. |

---

## 🧪 Verification & Testing

To test notification behavior during development:
1. Open the Developer Tools console (`F12`).
2. Execute:
   ```javascript
   new Notification("Test Alert", { body: "Testing native Windows notification delivery" });
   ```
3. Verify that the notification appears in the bottom-right system tray / Windows Action Center and the configured audio alert plays.
