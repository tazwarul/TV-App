# DekheFelo TV

Android TV WebView wrapper for https://dekhefelo.surge.sh/

## Compatibility
- Minimum Android: 7.0 (API 24)
- Landscape, immersive fullscreen
- Android TV launcher entry (LEANBACK_LAUNCHER)
- D-pad arrows, OK/Enter, Back handling
- JavaScript and DOM storage enabled for the hosted website

## Build APK
1. Open this folder in Android Studio (JDK 17, Android SDK 35 installed).
2. Allow Gradle sync.
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK output: `app/build/outputs/apk/debug/app-debug.apk`

Or push this project to a GitHub repository and run the **Build DekheFelo TV APK** workflow under Actions. Download the generated `DekheFelo-TV-APK` artifact.

## Important testing note
This project is configured for API 24+, but actual remote navigation depends partly on the website's HTML controls and focus order. Test on the target Android TV 7.0 device. If the website uses custom canvas/player controls or pointer-only UI, its web code may need TV-specific focus styling or key handling.
