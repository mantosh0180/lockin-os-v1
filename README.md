# LOCKIN OS — High-Accountability Mobile Routine & Execution Engine

Build your native Android APK automatically on GitHub Actions—zero local Android Studio setup required.

## What's Inside This Project
- **`www/index.html`**: Complete single-file Tactical Cyber-Minimalist mobile application (`#09090B` Obsidian UI, SVG Execution Ring, 7-Day Ledger Strip, Proof-of-Work Checkoffs, Focus Cage Timer, Adaptive AI Accountability Officer, 7-Day/28-Day Analytics & Heatmap, and Routine Architect).
- **`package.json` & `capacitor.config.json`**: Pre-configured Capacitor 7 Android wrapper with `@capacitor/local-notifications`.
- **`.github/workflows/build-apk.yml`**: Bulletproof GitHub Actions CI pipeline using Java 21, Android SDK, and Google's Maven Central mirror (eliminates HTTP 429 rate limits).

## How to Generate Your APK on GitHub
1. Extract all files from `lockin-os-v1.zip` and upload them directly to the root of your GitHub repository (`www/`, `.github/`, `package.json`, `capacitor.config.json`, `README.md`).
2. Open the **Actions** tab in your GitHub repository.
3. Select **Build LOCKIN OS APK** → click **Run workflow** (or push any commit to `main`).
4. Wait ~2–3 minutes for the green checkmark, scroll to **Artifacts**, and download **`lockin-os-apk`** (`app-debug.apk`).
