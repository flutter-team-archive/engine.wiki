##### The steps on this page only apply if you are actively working on the engine. If not, use the `flutter` command line tool to work on your application.

## 0: Prerequisites
- _Googler? [Read this first](https://docs.google.com/a/google.com/document/d/1Cjc18xH2qfHAFXmwnf1qHdop9o9t5as9LzB0avhPlj8/edit?usp=sharing) (use your @google.com account)_
- Install [depot_tools](https://www.chromium.org/developers/how-tos/install-depot-tools)
- Clone the [Flutter Engine](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) Repository
  - Referred to as `SRC_ROOT`
- Install [Xcode](https://developer.apple.com/xcode/downloads/), version 7.2 or later
- Install iOS 9 or later <sup>[(why?)](https://github.com/flutter/flutter/issues/852)</sup>

## 1: Updating the Engine Repository
- `git pull --rebase upstream master`
- `git clean -fdx` (careful, this will delete files in your repo!)
- `cd SRC_ROOT`
- `gclient sync`

## 2: Creating the Xcode project bundle
- Picking a build target
  - For iOS Devices (arm64): `sky/tools/gn --ios --runtime-mode=release`
    - You probably want this option.
  - For iOS Devices (armv7): `sky/tools/gn --ios --ios-force-armv7 --runtime-mode=release`
    - This is if you have an older (2012 or before) iPod Touch or iPhone.
      (We currently do not have universal builds.)
  - For iOS Simulator: `sky/tools/gn --ios --simulator --runtime-mode=release`
- Generating the Xcode project
  - Locate your OUT_DIR
    - Depending on the target above, the `OUT_DIR` directory will be one of (THIS MIGHT BE OUT OF DATE)
      - arm64: `out/ios_Release`
      - armv7: `out/ios_Release_armv7`
      - Simulator: `out/ios_sim_Release`
  - From `SRC_ROOT`: `ninja -C <OUT_DIR> -j12`
    - Attention Googlers: If the Goma compiler proxy is setup, use `-j800`
- The Xcode project files are in `OUT_DIR/Flutter/FlutterApplication.xcodeproj`

## 3: Running your Flutter project

- See the [Getting Started](http://flutter.io/getting-started/) guide on [flutter.io](http://flutter.io) for instructions on how to create a Flutter project.
- Use Xcode to open `FlutterApplication.xcodeproj`
- In Xcode, open `Local.xcconfig`
  - Update the the following variables:
    - `DART_SDK_PATH`: Path the dart SDK. The tools will will look for the `dart` and `pub` tools in the `bin` directory at this path
    - `FLUTTER_APPLICATION_PATH`: The path to Flutter application project containing your Dart code.
    - `FLUTTER_ROOT`: The path to the checkout of the Flutter repository (__NOT__ engine)
- Build and Run from Xcode as usual
  - Use the "Play" button in the Xcode UI or `Cmd-R`
  - You can only run on the device variant the Xcode project was built for
