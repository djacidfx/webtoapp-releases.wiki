# Deep-Linking & Custom Protocol Registration

> Register custom URI schemes (`myapp://`) in Windows and route incoming parameters seamlessly into your running web application.

---

## 🔗 What is Deep-Linking?

Deep-linking allows websites, emails, documentation, or other software to launch your installed desktop application and navigate to specific resources using custom URLs:

```text
myapp://open?project=marketing-q3
slack://channel?id=C024BE7LR
discord://invite/my-community
```

Common real-world use cases:
1. **OAuth 2.0 / SSO Callbacks**: A user logs in via a web browser (Google, GitHub, Auth0); the browser redirects to `myapp://auth-callback?token=XYZ`, passing authentication credentials into your desktop app.
2. **File & Project Launching**: Websites launch desktop editing tools directly from browser dashboards.
3. **Marketing & Email Links**: "Open in Desktop App" buttons inside confirmation emails.

---

## ⚙️ Enabling Protocol Registration (Tab 7)

In **Tab 7 (Deep Linking)** in WebToApp Studio Pro:
1. Check **"Enable Custom Protocol Registration"**.
2. Enter your custom URI scheme identifier (e.g., `myapp` or `superapp`).
   * Must contain only alphanumeric characters, dashes, and underscores.

### How Windows OS Protocol Registration Works
When the executable runs with Administrator rights (or when installed via Inno Setup / MSIX), WebToApp Studio writes the necessary Windows Registry keys under `HKEY_CLASSES_ROOT`:

```text
HKEY_CLASSES_ROOT\myapp
    (Default) = "URL:MyApplication Protocol"
    URL Protocol = ""
    shell\open\command
        (Default) = "C:\Path\To\MyApplication.exe" "%1"
```

---

## 📡 Handling Incoming Protocol URLs in JavaScript

When a user clicks a deep-link:
* If the app is **closed**: It launches with the custom URL as a startup argument.
* If the app is **already open**: The single-instance Mutex forwards the link to the existing running instance, focuses the window, and emits a custom DOM event.

### Listening in JavaScript
```javascript
// Listen for deep-links received at runtime or startup
window.addEventListener('app-protocol-launch', function(event) {
    const fullUrl = event.detail.url; // e.g. "myapp://project/42?action=edit"
    console.log("Deep link received:", fullUrl);
    
    // Parse URL parameters easily with standard URL API
    try {
        const parsed = new URL(fullUrl);
        const projectId = parsed.searchParams.get('project');
        const action = parsed.searchParams.get('action');
        
        // Navigate your single-page app router (React Router, Vue Router, etc.)
        navigateAppRoute(parsed.pathname, { projectId, action });
    } catch (e) {
        console.error("Failed to parse incoming deep-link:", e);
    }
});
```
