# Microsoft Store (MSIX) Publishing & Free Code Signing Guide

**WebToApp Studio Pro** includes native packaging for Windows 10 & 11 via the modern **MSIX (Windows App Package)** format, allowing you to publish your web apps and games directly to the **Microsoft Store** at **$0 code signing cost**.

---

## Why Publish to the Microsoft Store?

1. **$0 Code Signing Cost**: Commercial EV Code Signing certificates typically cost **$300 to $500/year** from vendors like DigiCert or Sectigo. When publishing to the Microsoft Store, **Microsoft automatically re-signs your app with Microsoft's trusted root certificate for free**.
2. **Instant Global Reach**: Your app is discoverable by over 1 billion Windows 10 & 11 users worldwide through the built-in Microsoft Store app.
3. **Seamless Silent Updates**: The Microsoft Store automatically handles delta background updates for all installed users without needing custom update infrastructure.
4. **Clean Sandbox / High Trust**: MSIX provides clean installations, robust uninstalls with zero registry pollution, and standard Windows integration (Start Menu, Taskbar, Windows Search).

---

## Prerequisites

* **Windows 10/11** with the **Windows SDK** installed (MakeAppx and SignTool). If you have Visual Studio or the Windows SDK installed, WebToApp Studio Pro auto-detects them automatically.
* A **Microsoft Partner Center** developer account (one-time fee of ~$19 USD for individuals, no recurring annual subscription).

---

## Configuring MSIX in WebToApp Studio Pro

In WebToApp Studio Pro, click the **Microsoft Store (MSIX)** pill in the top platform bar, or navigate to **Tab 6: Microsoft Store (MSIX)**.

| Setting | Description | Example |
|---|---|---|
| **Package Identity Name** | Unique package identifier from Partner Center | `12345DeveloperName.MyApp` |
| **Package Display Name** | The user-visible title shown in the Store | `My Desktop App` |
| **Publisher ID** | Your Partner Center Publisher ID (`CN=...`) | `CN=A1B2C3D4-5678-90AB-CDEF-1234567890AB` |
| **Publisher Display Name** | Public developer or company name | `Acme Software LLC` |
| **Package Version** | 4-part integer version required by MSIX | `1.0.0.0` |
| **Store Logo Background** | Solid background color for Start Menu & Store tiles | `#0f172a` |
| **Sign for Local Testing** | Generates RSA 2048 test cert for local sideloading | Checked (Default) |

> [!TIP]
> **Building for Testing vs. Production Submission**:
> * **For local testing**: Keep the default `CN=MyCompany` or enter any name, and keep **Sign MSIX for Local Testing** checked.
> * **For Microsoft Store submission**: Match the `Package Identity Name` and `Publisher ID` exactly to what Microsoft Partner Center displays in your app's **Product Identity** page.

---

## 5 Auto-Generated Store Visual Assets

WebToApp Studio Pro automatically scales and generates the 5 visual tile assets required by the Windows AppxManifest:

1. **StoreLogo.png** (50x50) — Microsoft Store search and listing thumbnail.
2. **Square150x150Logo.png** (150x150) — Medium Start Menu tile.
3. **Square44x44Logo.png** (44x44) — Taskbar icon and app list icon.
4. **Wide310x150Logo.png** (310x150) — Wide Start Menu tile.
5. **SplashScreen.png** (620x300) — High-DPI Windows splash loading screen.

All assets are cleanly placed in the `Assets/` subfolder inside the MSIX container.

---

## Local Sideloading & Testing (1-Click Trust)

Windows 10/11 requires any sideloaded `.msix` package to be signed with a certificate trusted in your machine's `TrustedPeople` certificate store.

WebToApp Studio Pro makes this seamless:
1. When the build finishes, the Build Complete dialog displays a **🔑 Trust Certificate for Local Testing** button.
2. Clicking this button runs the generated `Install-TestCertificate.ps1` script via an elevated Administrator prompt.
3. Once trusted, simply **double-click the generated `.msix` package** to install and test your app exactly as users will experience it from the Store.

```powershell
# Manual alternative: run as Administrator in the output folder
PowerShell -ExecutionPolicy Bypass -File .\Install-TestCertificate.ps1
```

---

## Submitting to the Microsoft Store

Follow these steps to submit your `.msix` to Microsoft Partner Center:

### Step 1: Reserve Your App Name
1. Log in to [Microsoft Partner Center](https://partner.microsoft.com/dashboard).
2. Go to **Apps and games** &rarr; **New product** &rarr; **MSIX or PWA app**.
3. Enter your app name and click **Reserve product name**.

### Step 2: Copy Product Identity
1. In your app dashboard, go to **Product management** &rarr; **Product Identity**.
2. Copy the following values into WebToApp Studio Pro:
   * **Package/Identity/Name** &rarr; `Package Identity Name`
   * **Package/Identity/Publisher** &rarr; `Publisher ID` (e.g. `CN=...`)
   * **Package/Properties/PublisherDisplayName** &rarr; `Publisher Display Name`

### Step 3: Build the MSIX
1. In WebToApp Studio Pro, click **BUILD MICROSOFT STORE (.MSIX)**.
2. The output `.msix` will be generated in your output directory (e.g., `MyApp_1.0.0.0_x64.msix`).

### Step 4: Upload and Publish
1. In Partner Center, start a new submission.
2. Under **Packages**, drag and drop your `.msix` file.
3. Complete the Store listings (screenshots, description, pricing).
4. Click **Submit to the Store**.

Microsoft will automatically review your application, sign it with Microsoft's official root certificate, and publish it to the global Microsoft Store catalog at **$0 code signing expense**.
