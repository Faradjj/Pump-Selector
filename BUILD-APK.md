# Build Pump Selector APK

**App:** Pump Selector  
**ID:** `com.pumpselector.app`  
**Offline:** Yes (PDF.js + app logic bundled; no INTERNET permission)

## Option A — Android Studio (recommended)

1. Install [Android Studio](https://developer.android.com/studio) (SDK 34 + JDK 17).
2. **File → Open** → select the `android` folder inside `pump-selector-app`.
3. Wait for Gradle sync (first time downloads dependencies).
4. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Install:
   - Debug APK: `android/app/build/outputs/apk/debug/app-debug.apk`
   - Copy to phone → open → Install.

## Option B — Command line

```bash
cd pump-selector-app/android
# needs ANDROID_HOME and a local Gradle wrapper jar from Android Studio once
./gradlew assembleDebug
# APK → app/build/outputs/apk/debug/app-debug.apk
```

## Signed release (for sharing / Play Store)

In Android Studio: **Build → Generate Signed App Bundle or APK** → APK → create keystore → release.

## After install

App appears as **Pump Selector** in the launcher.  
Opens full calculator offline — no browser chrome, no network required for calculations.
