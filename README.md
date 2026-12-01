# Battery Angel

Simple battery-saver app for Android (made for a Redmi 9A, MIUI 12). Sideload only.

## Build the APK
1. Install Android Studio (it brings the Android SDK and JDK 17).
2. File > Open > select this folder, wait for Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The file ends up in app/build/outputs/apk/debug/app-debug.apk. Copy it to the phone and install it
   (allow "install unknown apps" when asked).

Command line alternative: `gradle assembleDebug` (Gradle 8.x, JDK 17, ANDROID_HOME set).

## One-time setup on the phone
1. Open the app and tap "Allow modify system settings", then switch it on for Battery Angel.
2. Optional, for Battery saver mode and animations: enable Developer options and USB debugging
   (MIUI also needs "USB debugging (Security settings)"), plug into a PC and run:
   adb shell pm grant com.batteryangel.app android.permission.WRITE_SECURE_SETTINGS

## Files
- art/BatteryAngel-logo.png: app logo (1024 px). logo.svg is the source.
- art/watermark.svg / watermark.png: small transparent watermark shown at the bottom of the app.
- app/src/main/res/values/strings.xml: app name.
