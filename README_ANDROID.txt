PULSE RUSH DELUXE - Android app
===============================

This is now a buildable Android Studio project that wraps the included HTML5
game in an immersive landscape WebView.

PROJECT LOCATION
- settings.gradle
- app/build.gradle
- app/src/main/AndroidManifest.xml
- app/src/main/java/com/pulserush/deluxe/MainActivity.java
- app/src/main/assets/index.html

BUILD A DEBUG APK LOCALLY
1. Install Android Studio and Android SDK Platform 35.
2. Open this repository root in Android Studio.
3. Let Gradle sync.
4. Run Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK is written to:
   app/build/outputs/apk/debug/app-debug.apk

BUILD A DEBUG APK WITH GITHUB ACTIONS
1. Push this repository to GitHub.
2. Open Actions > Build PULSE RUSH DELUXE APK.
3. Run the workflow on main.
4. Download PULSE-RUSH-DELUXE-debug-APK from the completed run.

The output is a debug APK for testing. It is not signed for Google Play.
