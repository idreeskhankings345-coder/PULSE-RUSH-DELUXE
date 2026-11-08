PULSE RUSH DELUXE — ANDROID PROJECT
===================================

SCREEN / ORIENTATION
- Game world resolution: 1920 x 1080 logical pixels
- Aspect ratio: 16:9
- Android orientation: landscape
- On other screen shapes, the 16:9 playfield scales to fit and may show bars.

PROJECT STATUS
This is an Android Studio project source wrapper around the current HTML5 game.
It is NOT a compiled APK or signed Google Play App Bundle yet.

BUILD AN APK
1. Install Android Studio and the Android SDK (API 35).
2. Open this folder (the folder containing settings.gradle) in Android Studio.
3. Allow Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location.

BUILD FOR GOOGLE PLAY
1. In Android Studio choose Build > Generate Signed Bundle / APK.
2. Select Android App Bundle.
3. Create and safely store a release signing key.
4. Build the signed .aab and test it on real devices.
5. Complete Google Play Console's current developer verification, testing,
   store listing, privacy and content-rating requirements.

IMPORTANT
- The app currently wraps the included game in Android WebView.
- No real-money billing, online leaderboard backend, cloud saves, or multiplayer
  is implemented.
- This is a prototype foundation; test performance and all screen sizes.
- Google Play Console account holders must be 18+. If the developer is under 18,
  a parent/guardian must manage the developer account and publication.

Game update: includes 50 increasingly challenging stages, seven difficulty groups, a glowing end-of-level finish gate, and clearer in-game instructions.
