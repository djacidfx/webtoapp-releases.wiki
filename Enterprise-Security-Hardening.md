# Enterprise Security Hardening Suite

WebToApp Studio Pro incorporates multi-layered security protections designed for both donationware software authors and buyer deliverables.

---

## 1. AES-256 Web Asset Encryption Container (`AssetEncryptor`)
* **Zero Plaintext Files on Disk**:
  Local HTML, JS, CSS, Canvas games, and media assets are packaged into an encrypted binary container (`package/app.dat`) with magic header `W2AD`.
* **PBKDF2 Key Derivation**:
  Uses SHA-256 with 10,000 rounds and unique application context seeds combined with AES-256-CBC cipher with PKCS7 padding.
* **In-Memory Virtual Resource Streaming Engine**:
  Decrypted on demand in RAM memory streams via `CoreWebView2WebResourceRequested` with zero intermediate disk files or temporary folders.

---

## 2. Anti-Remote Debugging Protection
* Automatically scans, blocks, and strips `--remote-debugging-port` arguments from runtime execution.
* Prevents external browser debugging or memory injection into your compiled application.

---

## 3. Domain Whitelisting & Navigation Guardrails
* Whitelist specific domains (e.g., `myapp.com, api.myapp.com`) to restrict in-app navigation and block unauthorized external redirects.
* External link clicks strictly enforced to safe URL protocols (`http://`, `https://`, `mailto:`).

---

## 4. Credential & Autofill Protection
* Disables WebView2 built-in password auto-saving and form autofill to protect sensitive user credentials on shared or kiosk terminals.

---

## 5. Android R8 / ProGuard Obfuscation
* Generates `proguard-rules.pro` with bytecode minification and resource shrinking enabled (`isMinifyEnabled = true`, `isShrinkResources = true`).
* Enforces `network_security_config.xml` to block unencrypted HTTP cleartext traffic.
* Hardens runtime with `WebView.setWebContentsDebuggingEnabled(false)`.

---

## 6. Windows Authenticode Code Signing Pipeline (`CodeSigningService`)
* **Eliminate SmartScreen Warnings**:
  Post-build signing for exported desktop binaries (`.exe` / `.msi`) ensures users do not encounter "unknown publisher" warnings on Windows.
* **Dual Certificate Modes**:
  * **Local PFX File (OV)**: Supports `.pfx` / `.p12` files with private key password.
  * **Windows Certificate Store (EV)**: Supports EV certificates on hardware security tokens (SafeNet, YubiKey) via SHA-1 thumbprint.
* **Zero CLI Password Exposure Architecture**:
  `signtool.exe` cannot read passwords from standard input (`stdin`). Passing credentials via process arguments risks leaking sensitive keys into system process monitors and task managers. `CodeSigningService` loads certificates in memory and stages them ephemerally in `CurrentUser\My`, invokes `signtool.exe` via thumbprint, and removes the cert immediately after signing in a `finally` block.
* **RFC 3161 Timestamping**:
  Signs with `/fd SHA256` and queries RFC 3161 timestamp authorities (`http://timestamp.digicert.com /td SHA256`) to ensure the signature remains valid after certificate expiration.
* **Non-Blocking Failure & In-Place Retry**:
  If signing fails, the exported executable is kept intact on disk and an advisory warning is raised. The user can retry signing the existing binary in-place without rebuilding.
* **AES-256 PBKDF2 Password Encryption**:
  Optional "Remember Password" encrypts certificate passwords before saving to `.wtp` project configuration files. Plaintext passwords are never written to disk or logs.
