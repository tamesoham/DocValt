# DocVault — Offline Android Document Organizer (Android 13 / OnePlus Nord CE 5G)

A 100% offline, zero-cloud Android app with a dark soft-color UI and a matte-black folder icon.

## Features
- **Real Windows-like Folders** inside `/Documents/DocVault/` (create, nest, delete, browse).
- **Direct WhatsApp & System Share Receiver**: Share single or multiple PDFs/docs from WhatsApp → pick or create a folder → set the Document/Bill Date → Save.
- **Zero-Copy Move Import**: Pick files from your device (like `Downloads`) and move them straight into DocVault without keeping duplicates.
- **SHA-256 Duplicate Detection**: Alerts you if the exact same PDF already exists in your vault.
- **Date-Wise Timeline, Sort & Filter**: Assign custom bill/document dates, group by month, filter by date range, folder, or tags (`#medical`, `#electricity`), and auto-sum optional ₹ bill amounts.
- **Native PDF Page-1 Thumbnails** + opens docs in your installed PDF/Word viewer via `FileProvider`.

## Get Your `.apk` in ~2 Minutes via GitHub Actions (No Android Studio Needed)
1. Create a new **Private repository** on GitHub (e.g. `DocVault`).
2. Unzip `DocVault-Android.zip` and push all files (including `.github/workflows/build-apk.yml`) to `main`:
   ```bash
   cd DocVault-Android
   git init -b main
   git add .
   git commit -m "Initial DocVault"
   git remote add origin https://github.com/<your-username>/DocVault.git
   git push -u origin main
   ```
3. Open your GitHub repo → **Actions** tab → **Build DocVault APK** → wait ~2 minutes.
4. Download **`DocVault-APK`** from the **Artifacts** section, unzip it, and install `DocVault.apk` on your OnePlus Nord CE 5G.

## Build Locally (Terminal or Android Studio)
- **Android Studio**: Open the unzipped `DocVault-Android` folder → **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
- **Terminal**:
  ```bash
  gradle assembleDebug
  adb install app/build/outputs/apk/debug/app-debug.apk
  ```
