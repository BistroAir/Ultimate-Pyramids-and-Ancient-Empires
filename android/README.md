# Android app

This project packages the repository's `index.html` in an Android app. The guide
and day planner work offline; maps, historian links, and other external websites
open in another app and require an internet connection.

The planner's data is stored on the device, separately from any existing browser
copy. Uninstalling the app or clearing its storage deletes its saved plans.

## Build

Open the `android` directory in Android Studio, install Android SDK Platform 35
when prompted, and build a debug APK. Alternatively, with JDK 17 and Android
SDK Platform 35 installed, run from this directory:

```powershell
.\gradlew.bat assembleDebug
```

The Gradle wrapper downloads Gradle on its first run.

The APK is at `app\build\outputs\apk\debug\app-debug.apk`. Copy it to an Android
device running Android 6.0 or later and open it to install; Android may ask you
to allow installation from the app used to open the file. This is a debug build
for personal use, not a Play Store release.

Keep the debug signing key at `%USERPROFILE%\.android\debug.keystore` backed up
privately. Future builds must use the same key to update the app without
uninstalling it and losing saved plans.

Edit the root `index.html` to update the guide. The build copies it into the APK
and adjusts external links so Android can open them in the appropriate app.
