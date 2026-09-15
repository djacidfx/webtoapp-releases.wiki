# ðŸ›¡ï¸ Enterprise Security Hardening Suite

WebToApp Studio Pro incorporates multi-layered security protections designed for both commercial software authors and buyer deliverables.

---

## ðŸ”’ 1. AES-256 Web Asset Encryption Container (`AssetEncryptor`)
* **Zero Plaintext Files on Disk**:
  Local HTML, JS, CSS, Canvas games, and media assets are packaged into an encrypted binary container (`package/app.dat`) with magic header `W2AD`.
* **PBKDF2 Key Derivation**:
  Uses SHA-256 with 10,000 rounds and unique application context seeds combined with AES-256-CBC cipher with PKCS7 padding.
* **In-Memory Virtual Resource Streaming Engine**:
  Decrypted on demand in RAM memory streams via `CoreWebView2WebResourceRequested` with zero intermediate disk files or temporary folders.

---

## ðŸ›‘ 2. Anti-Remote Debugging Protection
* Automatically scans, blocks, and strips `--remote-debugging-port` arguments from runtime execution.
* Prevents external browser debugging or memory injection into your compiled application.

---

## ðŸŒ 3. Domain Whitelisting & Navigation Guardrails
* Whitelist specific domains (e.g., `myapp.com, api.myapp.com`) to restrict in-app navigation and block unauthorized external redirects.
* External link clicks strictly enforced to safe URL protocols (`http://`, `https://`, `mailto:`).

---

## ðŸ” 4. Credential & Autofill Protection
* Disables WebView2 built-in password auto-saving and form autofill to protect sensitive user credentials on shared or kiosk terminals.

---

## ðŸ“± 5. Android R8 / ProGuard Obfuscation
* Generates `proguard-rules.pro` with bytecode minification and resource shrinking enabled (`isMinifyEnabled = true`, `isShrinkResources = true`).
* Enforces `network_security_config.xml` to block unencrypted HTTP cleartext traffic.
* Hardens runtime with `WebView.setWebContentsDebuggingEnabled(false)`.