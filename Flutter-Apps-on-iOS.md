#### _If you already have the iOS SDK (FlutterApplication.xcodeproj), skip to step 3._

## 0: Prerequisites
- Clone the [Flutter Engine](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) Respository
  - Referred to as `SRC_ROOT`
- Clone the [Flutter](https://github.com/flutter/flutter) Respository
- Install the [Xcode Tools](https://developer.apple.com/xcode/downloads/)

## 1: Updating the Repository
- Save/commit your updates
- `git pull --rebase upstream master`
- `git clean -fdx` (the state of the repository is currently in flux. Just to be safe.)
- `gclient sync`

## 2: Building the SDK
- (One Time) Generate Ninja files
  - For iOS Devices (arm64): `sky/tools/gn --ios --release`
  - For iOS Devices (armv7): `sky/tools/gn --ios --ios-force-armv7 --release`
    - This is if you have an older iPod Touch or iPhone. We currently do not have universal builds
  - For iOS Simulator: `sky/tools/gn --ios --simulator --release`
- Invoke Ninja
  - Depending on the invocation above, the `OUT_DIR` directory will be one of
    - `out/ios_Release`
    - `out/ios_sim_Release`
  - From `SRC_ROOT`: `ninja -C <OUT_DIR> -j12`
    - If the Goma compiler proxy is setup, use `-j800`
- The SDK is in `OUT_DIR/SkySDK/FlutterApplication.xcodeproj`

## 3: Running your Dart Project
- In your Dart project, run `pub get`
- Open `FlutterApplication.xcodeproj` in `OUT_DIR`
- In Xcode, `Select Project -> FlutterApplication Target -> Build Settings -> FLUTTER_APPLICATION_PATH`
  - Set this path to to be the path to your Dart project
- In Xcode, `Select Project -> FlutterApplication Target -> Build Settings -> FLUTTER_ROOT`
  - Set this path to to be the path to your Flutter (__NOT__ engine) repository
- Build and Run from Xcode as usual
  - You can only run on the device variant the SDK was built for

![Xcode Setup](https://monosnap.com/file/UpgvuCuVrh9A7c7boUmeXUHAq4el83.png)

## Walkthrough
[![Screencast](http://img.youtube.com/vi/GZELASqmWGg/0.jpg)](http://www.youtube.com/watch?v=GZELASqmWGg)
