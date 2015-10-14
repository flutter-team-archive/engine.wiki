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
 * Land a patch that increases the version numbers in the following `pubspec.yaml` files:
   - `//sky/packages/sky_engine/pubspec.yaml`
   - `//sky/packages/sky_services/pubspec.yaml`
 * `git clean -f -d`
 * Run `git status` to verify that git reports `working directory clean`
 * `./sky/tools/big_red_button.py .`
 * Land a patch that updates:
   * Update `//sky/packages/sky/pubspec.yaml` to depend to the current versions of `sky_engine` and `sky_services` and increase the version number.
   * Update `//skysprites/pubspec.yaml` to depend on the current version of `flutter` and increase the version number.
 * `git clean -f -d`
 * Run `git status` to verify that git reports `working directory clean`
 * `./sky/tools/big_red_button.py . --stage-two`

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`
