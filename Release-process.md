Dart pub packages
-----------------

The `engine` repo publishes four pub packages:

 * `sky_engine` This package describes the Dart interface to the engine, i.e., the `dart:ui` library.
 * `sky_services` This package contains `mojom` definitions for a variety of services, many of which are implemented in this repository.
 * `flutter` This package contains the Flutter framework.
 * `flutter_sprites` This package contains the game framework.

To release these packages, please use the following process:

 * Verify that you have `gsutil` [installed](https://cloud.google.com/storage/docs/gsutil_install).
 * Verify that you are in the mojo-team group so that you can upload to Google Cloud Storage.
 * Verify that you have permission to upload the [`sky_engine`](https://pub.dartlang.org/packages/sky_engine), [`sky_services`](https://pub.dartlang.org/packages/sky_services), [`flutter`](https://pub.dartlang.org/packages/flutter), and [`flutter_sprites`](https://pub.dartlang.org/packages/flutter_sprites) Dart pub packages by looking at the list of "uploaders" on those pages. Anyone on that list can add you by running `pub uploader --package packagename add yourusername@gmail.com` where "packagename" is one of those package names and the e-mail address is the e-mail address associated with your Google e-mail account (this is authenticated with OAuth).
 * Land a patch that increases the version numbers in the following `pubspec.yaml` files:
   - `//sky/packages/sky_engine/pubspec.yaml`
   - `//sky/packages/sky_services/pubspec.yaml`
 * Run `git clean -f -d` from the root of your repository. (Warning: This will delete files. Run `git clean -n -d` to figure out which ones.)
 * Run `git status` to verify that git reports `nothing to commit, working directory clean`.
 * Run `./sky/tools/big_red_button.py .` from the root of your repository. This will completely recompile the entire engine, and so will take a while.
 * Land a patch that updates:
   * `//sky/packages/sky/pubspec.yaml` to depend on the new versions of `sky_engine` and `sky_services` (these are the version numbers you landed in the earlier step), and to increase the version number of the `flutter` package.
   * `//skysprites/pubspec.yaml` to depend on the new version of the `flutter` package (the one you use in this same patch) and to increase the version number of the `flutter_sprites` package.
 * Run `git clean -f -d` from the root of your repository again.
 * Run `git status` to verify that git still reports `nothing to commit, working directory clean`.
 * Run `./sky/tools/big_red_button.py . --stage-two` from the root of your repository.

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`
