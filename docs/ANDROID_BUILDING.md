# HaxeFlixel Android Build Guide

This guide will go over all of the necessary components needed to compile an Android build on HaxeFlixel.

Please notify me of any errors or missing steps, especially for non-Windows as those are only researched and not tested.

# JDK

JDK is needed for Android compilation. You can get JDK 17 [here](https://adoptium.net/temurin/releases/?version=17).
<br>
You can download the standalone files, or for Windows and macOS, you can get the installer.

# Android Installation

To install all the necessary Android components, this guide will be showing 2 ways of setting up Android components for compiling.

## #1: Android Studio
You can install Android tools by installing the Android Studio IDE.
Android Studio can make it easier to handle your project as everything has an interface that can be used.
<br>
If you do not need Android Studio and/or want an option that uses less storage space, you can skip to [#2](/docs/ANDROID_SETUP.md#2-sdk-manager-command-line).

### Installation:
1. Install the [Android Studio installer](https://developer.android.com/studio).
2. Go through the setup wizard and pick between "Standard" or "Custom".<br>"Custom" allows you to choose whether to install an AVD (Android Virtual Device) which can be used to emulate an Android build on your computer.
3. After installing, click "More Actions" then "SDK Manager".<br>Click on "SDK Tools" and make sure "Show package details" is checked on.<br>Install Android SDK Build-Tools 35.0.0 and NDK (Side by side) 27.0.12077973.

## #2: SDK Manager Command Line
The second way is to install the command line tools.

### Installation:
1. Get the [command line tools](https://developer.android.com/studio#command-line-tools-only).
2. Extract it to a folder.
3. Add the full path leading up to the `bin` folder to the PATH environment variable. How to do this depends on your OS.<br>You may also have to restart the terminal after adding it.
4. Run `android sdk install build-tools/35.0.0 ndk/27.0.12077973 platforms/android-35 platform-tools`.
5. Go to your SDK folder which can be found below, then add the path leading up to the `platform-tools` folder to the PATH environment variable. This is needed to test builds so that Lime can use ADB.<br>Again, you may have to restart the terminal after adding it.

# Configuring Paths

Run `lime setup android`, it will proceed to ask you for a series of paths.

For Android SDK, assuming that you haven't specified a custom path when installing, should be:
- Windows: `C:\Users\username\AppData\Local\Android\Sdk`
- macOS: `/Users/username/Library/Android/Sdk`
- Linux: `/home/username/Android/Sdk`

For Windows and macOS, If you used the JDK Installer, the JDK is stored in:
- Windows: `C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot`
- macOS: `/Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home`


Otherwise, use the path that you extracted it to.

This is what should be given afterwards:
- Android SDK: `path/to/sdk`
- Android NDK: `path/to/sdk/ndk/27.0.12077973` (The NDK should normally be installed inside the SDK folder)
- JDK: `path/to/jdk`

# Building

For haxelib/library setup, you can follow over to the [normal guide](/docs/BUILDING.md#building).

To compile for Android, run `lime test android`.

### How to Test a Build
- USB:
  - Go to your phone's developer options and turn on USB Debugging, then plug in a USB to your phone.<br>Note, for phones running MIUI/HyperOS, you also have to turn on Install via USB.
- Non-USB:
  - On your phone, go to developer options and turn on Wireless Debugging.
  - Press "Pair device with pairing code".
  - Run `adb pair IP:port` in which `IP` and `port` are replaced with what your phone shows under "IP address & port".
  - Input the code that it shows under "Wi-Fi pairing code".
- Android Virtual Device (AVD)
  - If you haven't installed any virtual devices, you can follow this [guide](https://developer.android.com/studio/run/managing-avds).
  - Run `lime test android -emulator`
- Emulators
  - While I don't recommend it, emulators like BlueStacks or Nox can be used to install the APK after building.