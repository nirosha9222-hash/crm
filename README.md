# N&N Fashion CRM — Android APK Build Guide

## Option 1: Build Automatically via GitHub (No Android Studio Needed)
1. Create a free GitHub repository and upload all files from this folder.
2. Open the **Actions** tab on GitHub and run **Build Android APK**.
3. Download the generated `NN-Fashion-CRM-APK` (`app-debug.apk`) and install it on your Android phone.

## Option 2: Build Locally with Android Studio
1. Make sure Node.js (v18+) and Android Studio are installed.
2. Run in this folder:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
