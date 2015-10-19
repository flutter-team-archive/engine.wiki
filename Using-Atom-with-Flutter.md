These instructions describe how to use Atom to work on the `flutter/engine` repo. To just use it to build Sky apps, see the plugin's [homepage](https://github.com/dart-atom/dartlang).

 - Install [Atom](https://atom.io/).

 - (Mac only) Launch Atom and in the `Atom` menu, select `Install Shell Commands`.

 - In a terminal, run:
   - `apm install linter dartlang`
   - Follow the normal [Sky Build process](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) to make sure you have an android_Debug directory.
   - (Mac only) `sudo python -m easy_install pyyaml`
   - `./sky/tools/setup_dart_analyzer out/android_Debug`

 - In Atom:
  - Open `Settings`
  - Click `Packages` button (on left)
  - Find the `dartlang` package, click its `Settings` button.
  - Set the `Dart SDK Location` field to `/path/to/engine/src/third_party/dart-sdk/dart-sdk`

 - Open Flutter's `ui` package so that `dart:ui` includes are found correctly:
  - `atom sky/packages/sky`
