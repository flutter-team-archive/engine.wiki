#### _If you already have the FlutterApplication.xcodeproj, skip to step 3._
#### Googler? [Read this...](https://docs.google.com/a/google.com/document/d/1Cjc18xH2qfHAFXmwnf1qHdop9o9t5as9LzB0avhPlj8/edit?usp=sharing)
## 0: Prerequisites
- Install [depot_tools](https://www.chromium.org/developers/how-tos/install-depot-tools)
- Clone the [Flutter Engine](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) Repository
  - Referred to as `SRC_ROOT`
- Install [Xcode](https://developer.apple.com/xcode/downloads/), version 7.2 or later
- Install iOS 9 or later <sup>[(why?)](https://github.com/flutter/flutter/issues/852)</sup>

## 1: Updating the Engine Repository
- `git pull --rebase upstream master`
- `git clean -fdx` (the state of the repository is currently in flux. Just to be safe.)
- `cd SRC_ROOT`
- `gclient sync`

## 2: Creating the Xcode project bundle
- Picking a build target
  - For iOS Devices (arm64): `sky/tools/gn --ios --release`
    - You probably want this option.
  - For iOS Devices (armv7): `sky/tools/gn --ios --ios-force-armv7 --release`
    - This is if you have an older (2012 or before) iPod Touch or iPhone.
      (We currently do not have universal builds.)
  - For iOS Simulator: `sky/tools/gn --ios --simulator --release`
- Generating the Xcode project
  - Locate your OUT_DIR
    - Depending on the target above, the `OUT_DIR` directory will be one of
      - arm64 or armv7: `out/ios_Release`
      - Simulator: `out/ios_sim_Release`
  - From `SRC_ROOT`: `ninja -C <OUT_DIR> -j12`
    - Attention Googlers: If the Goma compiler proxy is setup, use `-j800`
- The Xcode project files are in `OUT_DIR/Flutter/FlutterApplication.xcodeproj`

## 3: Running your Flutter project

- See the [Getting Started](http://flutter.io/getting-started/) guide on [flutter.io](http://flutter.io) for instructions on how to create a Flutter project.
- Use Xcode to open `FlutterApplication.xcodeproj`
- In Xcode, `Select Project -> FlutterApplication Target -> Build Settings -> FLUTTER_APPLICATION_PATH`
  - Set this path to to be the path to your Flutter project
- In Xcode, `Select Project -> FlutterApplication Target -> Build Settings -> FLUTTER_ROOT`
  - Set this path to to be the path to your Flutter (__NOT__ engine) repository
- Build and Run from Xcode as usual
  - Use the "play" button in the Xcode UI or Cmd-R
    - Make sure to select the `Runner` scheme. See screenshot.
  - You can only run on the device variant the Xcode project was built for

![Xcode Scheme](https://monosnap.com/file/jVTPdTzBV0su8lPC4EkAcyB20cemPU.png)
![Xcode Setup](https://monosnap.com/file/UpgvuCuVrh9A7c7boUmeXUHAq4el83.png)

## Walkthrough
[![Screencast](http://img.youtube.com/vi/GZELASqmWGg/0.jpg)](http://www.youtube.com/watch?v=GZELASqmWGg)