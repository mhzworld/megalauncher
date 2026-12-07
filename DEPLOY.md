# Deploying Mega Launcher

This guide covers getting the source, building the APK, installing it on a Google TV / Android TV, and making it the default home screen.

Source code: <https://github.com/mhzworld/megalauncher> (MIT License)

- [1. Requirements](#1-requirements)
- [2. Build the APK](#2-build-the-apk)
  - [Get the source](#get-the-source)
  - [Option A – Android Studio](#option-a--android-studio)
  - [Option B – Command line](#option-b--command-line)
  - [Signed release APK](#signed-release-apk)
- [3. Prepare the TV](#3-prepare-the-tv)
- [4. Install the APK](#4-install-the-apk)
- [5. Set Mega Launcher as the home screen](#5-set-mega-launcher-as-the-home-screen)
- [6. Updating](#6-updating)
- [7. Uninstall / restore the Google TV launcher](#7-uninstall--restore-the-google-tv-launcher)
- [8. Troubleshooting](#8-troubleshooting)

---

## 1. Requirements

| Item | Version |
|---|---|
| JDK | 17 or 21 (Android Studio's bundled JDK 21 works) |
| Android SDK | Platform 35, Build-tools 36.0.0, Platform-tools |
| Gradle | 9.6.0 (via the included wrapper – required by Android Gradle Plugin 9.5.1) |
| Android Studio | A version that supports **AGP 9.5** (check *Help → About*; older versions refuse to sync) |
| Git | Any recent version (to clone the repository) |
| TV | Google TV / Android TV 8.0 (API 26) or newer |

---

## 2. Build the APK

### Get the source

```powershell
git clone https://github.com/mhzworld/megalauncher.git
cd megalauncher
```

No Git? On the GitHub page choose **Code → Download ZIP** and extract it.

To update an existing copy later: `git pull`.

### Optional – bundle sample background pictures

Copy image files (JPEG, PNG, WebP, GIF, BMP, HEIC/HEIF, AVIF) into `app/src/main/assets/backgrounds/` before building. Every image in that folder is packed into the APK and offered on the TV under *Launcher settings → Background → Image / GIF / WebP → Built-in pictures*, next to the TV's own files. No code or Gradle change is needed; rebuild after adding or removing pictures. Prefer ~1920×1080 JPEG/WebP files – each one adds to the APK size.

### Option A – Android Studio

1. Install [Android Studio](https://developer.android.com/studio) (includes the Android SDK and JDK).
2. **File → Open** → select the cloned `megalauncher` folder.
3. Wait for Gradle sync. If prompted to upgrade Gradle or the Android Gradle Plugin, choose **Don't remind me / Cancel**.
4. **Build → Build App Bundle(s) / APK(s) → Build APK(s)** (or press **Run** to install straight onto a connected TV).
5. Click **locate** in the notification. Output:

   ```
   app/build/outputs/apk/release/app-release.apk
   ```

> **Release only.** The project has no debug variant – every build is the optimised release build (R8 + resource shrinking), because debug builds of Compose apps are noticeably laggy on a TV. *Build Variants* therefore only lists `release`. The release APK is signed with your local debug key, so it installs directly. Breakpoint debugging isn't available; use `adb logcat` for logs and crashes.

### Option B – Command line

1. Download **Command line tools only** from https://developer.android.com/studio (bottom of the page) and extract it so this file exists:

   ```
   %LOCALAPPDATA%\Android\Sdk\cmdline-tools\latest\bin\sdkmanager.bat
   ```

2. Install the SDK components and accept licences (PowerShell):

   ```powershell
   $sdk = "$env:LOCALAPPDATA\Android\Sdk"
   & "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" "platform-tools" "platforms;android-35" "build-tools;36.0.0"
   & "$sdk\cmdline-tools\latest\bin\sdkmanager.bat" --licenses
   ```

3. Create `local.properties` in the project root (not committed to git):

   ```properties
   sdk.dir=C\:\\Users\\<you>\\AppData\\Local\\Android\\Sdk
   ```

4. Build the release APK:

   ```powershell
   .\gradlew.bat assembleRelease
   ```

   Output: `app\build\outputs\apk\release\app-release.apk`

On macOS / Linux use `./gradlew assembleRelease` and `sdk.dir=/path/to/Android/sdk`. (`assembleDebug` doesn't exist – the debug variant is disabled.)

### Signed release APK (own key)

The release build above uses the debug key, which is fine for personal use. To sign with your own key instead:

1. Create a keystore once and **keep it safe** – the same key is needed for every future update:

   ```powershell
   keytool -genkeypair -v -keystore megalauncher.jks -alias megalauncher -keyalg RSA -keysize 2048 -validity 10000
   ```

2. Build:
   - **Android Studio**: **Build → Generate Signed App Bundle / APK → APK**, select the keystore, choose `release`.
   - Output: `app/build/outputs/apk/release/app-release.apk`

> Never commit the keystore or its passwords to source control.

---

## 3. Prepare the TV

1. **Settings → System → About** → select **Android TV OS build** 7 times until "You are now a developer" appears.
2. **Settings → System → Developer options**:
   - Turn on **USB debugging**.
   - On some models also turn on **Network debugging** / **Wireless debugging**.
3. Find the TV's IP address: **Settings → Network & Internet → (your network)**.

The PC and TV must be on the same network.

---

## 4. Install the APK

### Via adb (recommended)

`adb` is in `%LOCALAPPDATA%\Android\Sdk\platform-tools`.

```powershell
adb connect <TV-IP>:5555
adb install -r app\build\outputs\apk\release\app-release.apk
```

- Accept the **Allow USB debugging?** prompt on the TV the first time.
- On Android TV 11+ with *Wireless debugging*, use **Pair device with pairing code** on the TV and run `adb pair <TV-IP>:<pair-port>` first, then `adb connect <TV-IP>:<port>`.

### Without adb

- Copy the APK to a USB drive and open it with a file manager on the TV, or
- Use an app such as *Send Files to TV* or *Downloader*.
- Allow **Install unknown apps** for that app when prompted.

---

## 5. Set Mega Launcher as the home screen

Google TV usually ignores third-party launchers for the Home button. Disable the stock launcher so the Home button opens Mega Launcher:

```powershell
adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
```

Then press **Home** on the remote. If asked, choose **Mega Launcher** and **Always**.

> On some devices the stock launcher package may differ. List candidates with:
>
> ```powershell
> adb shell cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.HOME
> ```

Optional – also disable the Google TV setup/home helper if Home still opens the stock launcher:

```powershell
adb shell pm disable-user --user 0 com.google.android.tungsten.setupwraith
```

Optional – let Mega Launcher switch the TV's screensaver to the one you choose in its settings:

```powershell
adb shell pm grant com.megalauncher android.permission.WRITE_SECURE_SETTINGS
```

Optional – allow Mega Launcher to add Android app widgets as gadgets (Android TV has no on-screen prompt for this):

```powershell
adb shell appwidget grantbind --package com.megalauncher --user 0
```

**No PC?** Both optional permissions can be granted on the TV itself: install [Shizuku](https://github.com/RikkaApps/Shizuku/releases), start it via *Wireless debugging* (Android 11+), then open **Launcher settings → Permissions → Allow app widgets & screensaver switching**. Shizuku does not root the TV.

---

## 6. Updating

Get the latest source (`git pull`), build a new APK and install over the existing one (settings and profiles are kept):

```powershell
adb install -r app\build\outputs\apk\release\app-release.apk
```

Updates install over a previously installed debug build too, as long as both were signed with the same key (the default debug key on the same PC). If you switch to your own keystore, or build on a different PC, uninstall first (settings will be lost).

---

## 7. Uninstall / restore the Google TV launcher

```powershell
adb shell pm enable com.google.android.apps.tv.launcherx
adb shell pm enable com.google.android.tungsten.setupwraith   # only if you disabled it
adb uninstall com.megalauncher
```

Reboot the TV afterwards.

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| Gradle sync fails with "requires Gradle 9.6.0" or similar | Make sure `gradle/wrapper/gradle-wrapper.properties` points to `gradle-9.6.0-bin.zip`, and in Android Studio set *Settings → Build Tools → Gradle → Distribution* to the wrapper. |
| "This version of Android Studio cannot open this project" / AGP 9.5.1 not supported | Update Android Studio to a version that supports AGP 9.5. |
| `The 'org.jetbrains.kotlin.android' plugin is no longer required` | AGP 9 compiles Kotlin itself – remove `org.jetbrains.kotlin.android` from the build files (it was removed in 0.2.0). |
| `SDK location not found` | Create `local.properties` with `sdk.dir=...` (see step 2). |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | An APK with a different signing key is installed. Run `adb uninstall com.megalauncher` and install again. |
| `Task 'assembleDebug' not found` / no `debug` in *Build Variants* | Expected – the project is release-only. Use `assembleRelease` (or just **Run** / **Build APK(s)** in Android Studio). |
| Release build fails with R8 / "Missing class" errors | Add a keep rule to `app/proguard-rules.pro` for the class named in the error and rebuild. |
| Home button still opens Google TV | Disable the stock launcher (step 5) and reboot. |
| `adb connect` fails | Check the IP, that debugging is enabled, and that the TV and PC are on the same network. |
| Weather shows "Weather unavailable" | Check the weather.com API key, or clear it to use Open-Meteo. |
| Prayer times don't load | Check internet access to `www.e-solat.gov.my`, then use *Refresh prayer times now* in settings. |
| "4K TV Optimized" makes no visible difference | *Launcher settings → Display* shows `interface 1920×1080`: the TV draws apps at 1080p and upscales them (common on Google TV devices), so no app can be sharper. Turn the option off to save RAM. Check with `adb shell wm size` (`3840x2160` = true 4K interface). |
| "Browse images" shows nothing | Copy images to the TV's *Pictures* or *Download* folder and allow the storage permission. |
| "Built-in pictures" option is missing | The APK was built with no images in `app/src/main/assets/backgrounds/`. Add image files there (not in a sub-folder; names starting with `.` or `_` are ignored) and rebuild. |
| No system file picker | Many Google TV devices don't include one – use *Browse images on this TV* or a web link. |
| Video background doesn't play | A message explains why (e.g. the TV can't decode the format). Use an **H.264 MP4 at 1080p** – the most widely supported format; 4K, HEVC 10-bit or AV1 videos only play on TVs whose decoder supports them. |
