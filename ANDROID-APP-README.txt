BCB SHOP MANAGER - ANDROID APP BUILD

This project is configured to package the existing React app as a standalone Android APK
using Capacitor. It is NOT a Chrome "Add to Home screen" installation.

IMPORTANT:
- The APK contains the app's web UI and runs in Android System WebView inside its own app window.
- Chrome does not need to open.
- This first workflow creates a DEBUG APK for testing, not a Play Store release.
- A signed release APK/AAB and Play Store publishing need a separate signing setup.
- The first GitHub Actions build has not yet been run or verified.

HOW TO BUILD:
1. Upload the CONTENTS of this folder to a new GitHub repository (for example: bcb-shop-manager).
2. Open the repository's Actions tab.
3. Select "Build BCB Shop Manager Android APK".
4. Press "Run workflow", or push a commit to main.
5. When the workflow succeeds, open that run and download the artifact named
   "BCB-Shop-Manager-Android-APK".
6. Extract the artifact to get app-debug.apk, then install it on an Android device.

APP ID: com.bcbshop.manager

Do not put Firebase private service-account keys or passwords in the repository.
