Dart pub packages
-----------------

The `sky_engine` repo publishes three pub packages:

 * `sky_engine` This package describes the Dart interface to the engine, i.e., the `dart:sky` library.
 * `sky_services` This package contains `mojom` definitions for a variety of services, many of which are implemented in this repository.
 * `sky` This package contains the Sky framework.

To release these packages, please use the following process:

 * Verify that you have permission to upload the `sky_engine`, `sky_services`, and `sky` Dart pub packages
 * Increase the version numbers in the follow `pubspec.yaml` files:
   - `//sky/packages/sky_engine/pubspec.yaml`
   - `//sky/packages/sky_services/pubspec.yaml`
   - `//sky/packages/sky/pubspec.yaml`
 * Land your change
 * `git checkout upstream/master -b pub`
 * `git clean -f -d`
 * Run `git status` to verify that git reports `working directory clean`
 * `./sky/tools/big_red_button.py /path/to/sky_engine/src`
 * `git branch -D pub`
 * Update `//sky/packages/sky/pubspec.yaml` to depend to the current versions of `sky_engine` and `sky_services`.
 * Land your change
 * `git checkout upstream/master -b pub`
 * `git clean -f -d`
 * Run `git status` to verify that git reports `working directory clean`
 * `./sky/tools/big_red_button.py /path/to/sky_engine/src --stage-two`

Sky Demo
--------

- (First time only) Install Google API client library:
  - [https://developers.google.com/api-client-library/python/start/installation](https://developers.google.com/api-client-library/python/start/installation)
- Add release notes to SkyDemo:
  - `vi sky/sdk/example/demo_launcher/apk/release_notes/0.0.20.txt`
  - `git add sky/sdk/example/demo_launcher/apk/release_notes/0.0.20.txt`
  - `git commit -a`
  - `git push upstream HEAD:master`
- Make sure you're fully up to date `git pull --rebase; gclient sync`
- `ninja -C out/android_Release`
- Test the built executable on your phone: `adb install out/android_Release/apks/SkyDemo.apk`
- Tag the release
  - `git tag -a demo_apk_20 -m "Tag for SkyDemo.apk v0.0.20"`
  - `git push upstream demo_apk_20`
- `./sky/tools/publish_apk.py org.domokit.sky.demo out/android_Release/apks/SkyDemo.apk sky/sdk/example/demo_launcher/apk/release_notes/0.0.20.txt`

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`
