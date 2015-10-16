Dart pub packages
-----------------

The `engine` repo publishes four pub packages:

 * `sky_engine` This package describes the Dart interface to the engine, i.e., the `dart:ui` library.
 * `sky_services` This package contains `mojom` definitions for a variety of services, many of which are implemented in this repository.
 * `flutter` This package contains the Flutter framework.
 * `flutter_sprites` This package contains the game framework.

To release these packages, please use the following process:

 * Verify that you have permission to upload the `sky_engine`, `sky_services`, `flutter`, and `flutter_sprites` Dart pub packages
   * You should be a member of the mojo-team group
 * Verify that you have `gsutil` [installed](https://cloud.google.com/storage/docs/gsutil_install).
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
