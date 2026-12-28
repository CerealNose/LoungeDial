# LoungeDial · Free public beta 1

<img src="assets/logo.png" width="240" alt="LoungeDial">

[![Join Jarvis Pocket Works Testers](https://img.shields.io/badge/Join-Jarvis_Pocket_Works_Testers-673AB7?logo=googlegroups&logoColor=white)](https://groups.google.com/g/jarvis-pocket-works-testers)

A quiet, ad-free home screen for Android TV. Put your two favourite apps on the remote’s Up and Down path, with the clock, all your apps and Settings close by. Plex and YouTube are the starting shortcuts. LoungeDial provides no streams and leaves ads inside other apps unchanged.

**[Download LoungeDial.apk](https://github.com/CerealNose/LoungeDial/releases/download/v0.1.0-beta.1/LoungeDial.apk)** · [SHA-256](https://github.com/CerealNose/LoungeDial/releases/download/v0.1.0-beta.1/SHA256SUMS.txt) · [Privacy](PRIVACY.md) · [Feedback](https://github.com/CerealNose/LoungeDial/issues)

![LoungeDial home screen with Plex and YouTube](assets/home.png)

[Website and quick tour](https://cerealnose.github.io/LoungeDial/) · [Share your test results](https://cerealnose.github.io/LoungeDial/#feedback)

## Compatibility

Android TV 8.0 or later with a directional remote. This free binary beta appears as 0.1-preview in Android. Source code is private. Use the APK under Releases to install.

Tested with ADB key events on a 2019 NVIDIA SHIELD TV running Android TV 11 at 1080p. Home, Back, app launches, changing favourites and restoring the previous launcher worked. LoungeDial also started automatically after reboot with both favourites intact. Other models are untested and some TVs restrict changing Home.

## Try without changing Home

Use Android platform tools with one authorised device connected. Leave the existing launcher enabled. Save the output of the first command. If a chooser appears, select your existing launcher for a single use.

```sh
adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
adb install LoungeDial.apk
adb shell am start -n io.github.cerealnose.loungedial/.Home
```

Up and Down move between the shortcuts and Apps. To replace either favourite, highlight it and press Left. Pick an app with OK or cancel with Back. Selecting the other favourite swaps them. A missing default opens the picker. Press Right from Apps for Settings. Press Home to return to the previous launcher when testing. Restore the device's prior debugging settings when finished.

## Optional Home test on a personal device with user 0

Skip this if the first command did not identify a working, specific existing launcher. Do not disable system apps. Confirm the TV accepts the change before proceeding.

```sh
adb shell cmd package set-home-activity --user 0 io.github.cerealnose.loungedial/.Home
adb shell input keyevent 3
```

Replace PREVIOUS_COMPONENT below with the original activity saved earlier. Confirm the previous Home opens before removing the preview.

```sh
adb shell cmd package set-home-activity --user 0 PREVIOUS_COMPONENT
adb shell input keyevent 3
```

If you want to remove this beta and its favourites after restoring Home, run `adb uninstall io.github.cerealnose.loungedial`.

## [Report a test or bug](https://github.com/CerealNose/LoungeDial/issues/new)

Include the device model, Android version, what happened when pressing Home after a restart and whether changing both favourites worked. Leave out personal data, IP addresses, device serials and account details. Independent app, unaffiliated with streaming providers and TV manufacturers.

