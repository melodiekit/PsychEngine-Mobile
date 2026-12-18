# HaxeFlixel Android Setup Guide

This guide will go over all of the necessary components needed to compile an Android build on HaxeFlixel.

Please notify me of any errors or missing steps, especially for non-Windows as those are only researched and not tested.

# Java JDK

Java JDK is needed for Android compilation. You can get JDK 17 [here](https://adoptium.net/temurin/releases/?version=17).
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
3. After installing, click "More Actions" then "SDK Manager".<br>Click on "SDK Tools" and make sure "Show package details" is checked on.<br>Install Android SDK Build-Tools 34.0.0 and NDK (Side by side) 25.2.9519653.

## #2: SDK Manager Command Line
The second way is to install the command line tools.

### Installation:
1. Get the [command line tools](https://developer.android.com/studio#command-line-tools-only).
2. Extract it to a folder.
3. Add the full path to the `bin` folder to the PATH environment variable.
4. Run `sdkmanager --install "build-tools;34.0.0" "ndk;25.2.9519653" "platforms;android-35"`

# Lime Setup

Run `lime setup android`, it will proceed to ask you for a series of paths.

For Android SDK/NDK, this depends on how you installed it.
<br>
If you did an Android Studio installation:
- Windows: `C:\Users\username\AppData\Local\Android\Sdk`
- macOS: `/Users/username/Library/Android/Sdk`
- Linux: `/home/username/Android/Sdk`


Otherwise, it's wherever you extracted it.

For Windows and macOS, If you used the JDK Installer, the JDK is stored in

- Windows: `C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot`
- macOS: `/Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home`


Otherwise, use the path that you extracted it to.

# Building

You can now follow over to the [normal guide](/docs/BUILDING.md#building) and run `lime test android`.