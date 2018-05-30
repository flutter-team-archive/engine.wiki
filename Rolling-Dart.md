## What am I even doing here?

Flutter is a series of connected repositories. Within each repository there are files (normally named `DEPS`) which determine which version of the other repositories the repository currently works with.

The three relevant repositories for this document are:

* Flutter.  This is the top half of the Flutter project: [flutter/flutter on GitHub](https://github.com/flutter/flutter)
* Engine.  This is the Flutter Engine, the lower half of the Flutter project : [flutter/engine on GitHub](https://github.com/flutter/engine).
* Dart SDK.  This is the language used for big parts of Flutter : [dart-lang/sdk on GitHub](https://github.com/dart-lang/sdk)

Your mission is to update the version of the Dart SDK that the Engine uses, and then update the version of the Engine that Flutter uses, so that Flutter gets the latest Dart.

Plot twist: The Flutter repo does not use a `DEPS` file and `gclient` for its dependencies.  Instead, the Flutter Engine version is in `flutter/bin/internal/engine.version`.

## Rolling the version of Dart used by the engine 

0.  If not already installed, setup flutter (e.g. in `~/flutter`) and Android Studio (e.g. in `~/android-studio`, see [here](https://flutter.io/setup/#android-setup), but clone master branch, not alpha as in the instructions).
1.  Disable the [Skia-Flutter Auto-Roller](https://skia-flutter-roll.skia.org/#) to avoid having to deal with merge conflicts of the license files during the SDK roll. This will save you from a world of pain.
2.  Follow [CONTRIBUTING.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) to get a flutter/engine checkout (e.g. in ~/engine, not under ~/flutter of step 0).  Make sure it's up to date (`git pull --rebase && gclient sync`) and builds cleanly by following the instructions [here](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md#android-cross-compiling-from-mac-or-linux). If you run on glinux (rodete), you need to patch the scripts `install-build-deps-android.sh` and `install-build-deps.sh` (see [issue](https://github.com/flutter/flutter/issues/13460)). 
3.  Follow the instructions [here](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md#contributing-code) to create a patch for updating the dart revision. Select a target Dart revision, typically use the [latest revision](https://github.com/dart-lang/sdk/commits/master). Check that the tests for that revision have all passed (all green) on the [Dart buildbot](https://build.chromium.org/p/client.dart/console) and the [Internal Dart Flutter buildbot](https://uberchromegw.corp.google.com/i/client.dart.internal/waterfall?show=flutter-engine-linux).
4.  Update `dart_revision` in [DEPS](https://github.com/flutter/engine/blob/master/DEPS) to your selected revision. Invoke `gclient sync` in the src directory to ensure versions corresponding to the DEPS file are synched up.
5.  Update all Dart-dependent DEPS entries using the corresponding values from `dart/sdk/DEPS` file, you can read its contents using this link pattern: `https://github.com/dart-lang/sdk/blob/$DART_REVISION/DEPS`. You can also use `engine/src/tools/dart/create_updated_flutter_deps.py` to retrieve list of up-to-date dart dependencies, which does lookup described above automatically. The output (except for the line 'dart_git': '???') needs to be copied manually into DEPS. If the list of library source files or patch files is modified, update the file [libraries.yaml](https://github.com/flutter/engine/blob/master/lib/snapshot/libraries.yaml) and regenerate the corresponding json file.
6.  Invoke `gclient sync` in the src directory to ensure versions corresponding to the DEPS file are synched up
7.  Build the debug, profile, and release versions of the engine, following the normal [Contributing.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md#building-all-the-builds-that-matter-on-linux-and-android) instructions. Note: you will need to build the host versions of the engine too so that you can test with the --preview-dart-2 option. Here is a script with the build commands:
```
#!/bin/bash -e

set -ex

cd ~/engine/src
flutter/tools/gn --goma --unoptimized --runtime-mode=debug
flutter/tools/gn --goma --runtime-mode=profile
flutter/tools/gn --goma --runtime-mode=release
flutter/tools/gn --goma --android --unoptimized --runtime-mode=debug
flutter/tools/gn --goma --android --unoptimized --runtime-mode=profile
flutter/tools/gn --goma --android --unoptimized --runtime-mode=release
flutter/tools/gn --goma --android --runtime-mode=debug
flutter/tools/gn --goma --android --runtime-mode=profile
flutter/tools/gn --goma --android --runtime-mode=release
cd out
find . -mindepth 1 -maxdepth 1 -type d | xargs -n 1 sh -c 'ninja -C $0 -j1000 || exit 255'
```
8.  Test the engine version you just built against the top of tree flutter/flutter version using the [--local-engine option ](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md#general) against the flutter gallery app.

```
cd $FH/examples/flutter_gallery
flutter run --release --local-engine=android_release
flutter run --release --no-preview-dart-2 --local-engine=android_release
flutter run --local-engine=android_debug_unopt
flutter run --no-preview-dart-2 --local-engine=android_debug_unopt
flutter test --local-engine=host_debug 

```
In the debug version of flutter, run flutter_gallery and do a hot-reload and hot-restart of the app and ensure they both work.

```
cd $FH/packages/flutter
flutter test --local-engine=host_debug
```

9.  Make sure your path contains `engine/src/third_party/dart/tools/sdks/linux/dart-sdk/bin`, run the script `flutter/travis/licenses.sh` in the src directory, update `flutter/travis/licenses_golden/licenses_third_party` by copying `out/license_script_output/licenses_third_party` into it. Include this change in your pull request.
10. It is useful to include the output of `git log --oneline <old revision>..<new revision>` (executed in the Dart SDK repository) in the commit message.
11.  `git push origin <your_roll_branch_name>`
12.   Get a code review of the pull request done, check to make sure the [flutter engine build bot](https://build.chromium.org/p/client.flutter/console) is green and merge the pull request
13.   Wait for the [flutter engine build bot](https://build.chromium.org/p/client.flutter/console) to build your change and go green.
14.  Re-enable the [Skia-Flutter Auto-Roller](https://skia-flutter-roll.skia.org/#) if it was disabled as part of the SDK roll.
15.  Once the bot cycles green, go over and update flutter/flutter using the process documented here [roll flutter/flutter's engine revision](https://github.com/flutter/engine/wiki/Release-process). **Please pick an engine revision that only has the Dart roll in it. For this you may have to make two commits: first a revision just before the dart roll and next with a revision that has the dart roll in it**. After merging the PR to update flutter's engine version monitor the flutter [build bots](https://flutter-dashboard.appspot.com/build.html), If there is a failure, revert your flutter/flutter PR and also revert the dart roll in flutter/engine, debug the problem and fix it or file a P0 issue against Dart. Please monitor the [flutter benchmarks dashboard](https://flutter-dashboard.appspot.com/benchmarks.html) and if any regressions are noticed please file P0 issues for all regressions. The next roll is blocked until these issues/regressions are fixed. 
