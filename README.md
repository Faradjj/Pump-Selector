# Pump Selector (Android)

| | |
|--|--|
| **App name** | Pump Selector |
| **Application ID** | `com.pumpselector.app` |
| **Offline** | Full (no INTERNET permission; PDF.js bundled) |
| **Shell** | Native Android WebView |

## Quick start
See **BUILD-APK.md** — open the `android/` folder in Android Studio and build the APK.

## Contents
- `www/` — offline web app (source)
- `android/` — native project (WebView loads `assets/public/index.html`)
- `capacitor.config.json` — reserved if you later switch to Capacitor CLI
