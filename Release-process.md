Dart pub packages
-----------------

The `engine` repo publishes four pub packages:

 * `sky_engine` This package describes the Dart interface to the engine, i.e., the `dart:ui` library.
 * `sky_services` This package contains `mojom` definitions for a variety of services, many of which are implemented in this repository.
 * `flutter` This package contains the Flutter framework.
 * `flutter_sprites` This package contains the game framework.

(It may one day also publish the `flx` package.)


To release these packages, please use the following process:

 * Verify that you have `gsutil` [installed](https://cloud.google.com/storage/docs/gsutil_install).
 * Verify that you are in the mojo-team group so that you can upload to Google Cloud Storage.
 * Verify that you have permission to upload the [`sky_engine`](https://pub.dartlang.org/packages/sky_engine), [`sky_services`](https://pub.dartlang.org/packages/sky_services), [`flutter`](https://pub.dartlang.org/packages/flutter), and [`flutter_sprites`](https://pub.dartlang.org/packages/flutter_sprites) Dart pub packages by looking at the list of "uploaders" on those pages. Anyone on that list can add you by running `pub uploader --package packagename add yourusername@gmail.com` where "packagename" is one of those package names and the e-mail address is the e-mail address associated with your Google e-mail account (this is authenticated with OAuth).
 * Run `git pull --ff-only && gclient sync` to ensure you're at top-of-tree.
 * Run `dart sky/tools/pubspec_maintenance/rev_flutter.dart` to update all the `pubspec.yaml` files.
 * If the [`sky_tools` package](https://pub.dartlang.org/packages/sky_tools) has been [updated](https://github.com/flutter/tools/wiki/Release-process), manually update the `sky/packages/sky/pubspec.yaml` file to reference the new version.
 * Review and land the changes in your tree (which should only be changes to `pubspec.yaml` files).
 * Run `git clean -f -d` from the root of your repository. (Warning: This may delete files. Run `git clean -n -d` to figure out which ones.)
 * Run `git status` to verify that git reports `nothing to commit, working directory clean`.
 * Run `./sky/tools/big_red_button.py .` from the root of your repository. This will completely recompile the entire engine, and so will take a while.

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`
