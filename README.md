# ARMY BARRACKS — Android APK project

This package contains the uploaded game HTML and the uploaded 1024×1024 ARMY BARRACKS logo.

## Included
- `index.html` — your uploaded game
- `assets/icon-only.png` — the supplied app icon source
- `package.json` — Capacitor dependencies
- `capacitor.config.json` — Android app identity and web folder
- `.github/workflows/build.yml` — GitHub Actions APK workflow

## GitHub setup
1. Create a new GitHub repository.
2. Extract this ZIP and upload **the contents** of this folder to the repository root (not the outer folder).
3. Make sure the default branch is named `main` or `master`.
4. Open the repository's **Actions** tab.
5. Select **Build ARMY BARRACKS Android APK** and press **Run workflow**, or push a commit.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, scroll to **Artifacts**, and download `army-barracks-debug-apk`.
8. Extract the downloaded artifact ZIP. It contains the APK.

## Important
- The workflow creates the Android project during each run. Do not upload a pre-existing `android/` folder from another Capacitor project.
- This workflow creates a **debug APK** for testing and direct installation. A Play Store release needs a separately signed release build and signing credentials.
- The app ID is `com.everestgames.armybarracks`. Choose your final ID before publishing; changing it later makes Android treat it as a different app.
- Your HTML contains a large amount of embedded game content. Keep the complete `index.html` file intact.
