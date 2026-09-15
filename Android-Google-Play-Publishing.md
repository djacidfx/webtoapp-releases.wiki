# Android & Google Play Publishing Guide

WebToApp Studio Pro generates a complete, production-ready **Android 14 (API 34)** Gradle project in Kotlin DSL that can be imported directly into **Android Studio** or compiled into `.aab` / `.apk` packages.

---

## 📱 Device Compatibility & OS Coverage
WebToApp Studio Pro automatically configures industry-standard SDK ranges to maximize device reach while meeting Google Play requirements:
* **Minimum SDK (`minSdk = 24`)**: Supports **Android 7.0 (Nougat)** through **Android 14 (Upside Down Cake)** and Android 15. This provides immediate compatibility with **over 96.3% of all active Android smartphones, tablets, and kiosks worldwide**.
* **Target SDK (`targetSdk = 34`)**: Meets Google Play Console's mandatory requirement that all new apps and updates target API 34+, ensuring zero submission warnings or rejections.
* **Modern Toolchain**: Java 17 & Java 21 compatibility, Gradle 8.7 wrapper, Android Gradle Plugin 8.4.2+, AndroidX Jetifier enabled (`gradle.properties`), and ProGuard/R8 bytecode obfuscation.

---

## Architecture & Features
* **Modern WebViewAssetLoader**: Serves local static files via `https://appassets.androidplatform.net/`, bypassing Android CORS restrictions.
* **Android Gestures & Lifecycle**:
  * Native swipe-down pull-to-refresh (`SwipeRefreshLayout`).
  * Hardware acceleration for 60fps animations.
  * Orientation lock: Portrait, Landscape, or Sensor-adaptive.
  * Keep Screen On (WakeLock) for video players and games.
* **Permissions Configuration**: Toggle Camera, Microphone, and External Storage permissions in Tab 5.

---

## Google Play Console Submission Steps

### Step 1: Open in Android Studio
1. Unzip the generated archive (e.g. `MyProject_Android_Studio_Project.zip`).
2. Launch **Android Studio** and select **Open**.
3. Choose the unzipped folder and allow Gradle to sync.

### Step 2: Build Signed App Bundle (.aab)
1. In Android Studio, go to **Build > Generate Signed Bundle / APK**.
2. Select **Android App Bundle (.aab)** and click **Next**.
3. Select your Keystore path, enter passwords, and select `release` build variant.
4. Click **Create** to compile your optimized production bundle.

### Step 3: Google Play Console Upload
1. Log in to [Google Play Console](https://play.google.com/console).
2. Create an App or select your existing application.
3. Navigate to **Production > Create new release**.
4. Upload your generated `.aab` bundle.
5. Fill in release notes and click **Save > Review release > Start rollout to Production**.
