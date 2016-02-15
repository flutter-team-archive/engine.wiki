Dart pub packages
-----------------

The `engine` repo publishes two pub packages:

 * `sky_engine` This package describes the Dart interface to the engine, i.e., the `dart:ui` library.
 * `sky_services` This package contains `mojom` definitions for a variety of services, many of which are implemented in this repository.

To release these packages, please use the following process on a Linux machine that has [previously been configured](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) to build the engine for Android:

 * Verify that the [iOS Buildbot](http://208.52.189.105:8010/waterfall) is green
 * Verify that you have `gsutil` [installed](https://cloud.google.com/storage/docs/gsutil_install).
 * Verify that you are in the mojo-team group so that you can upload to Google Cloud Storage.
 * Verify that you have permission to upload the [`sky_engine`](https://pub.dartlang.org/packages/sky_engine) and [`sky_services`](https://pub.dartlang.org/packages/sky_services) Dart pub packages by looking at the list of "uploaders" on those pages. Anyone on that list can add you by running `pub uploader --package packagename add yourusername@gmail.com` where "packagename" is one of those package names and the e-mail address is the e-mail address associated with your Google e-mail account (this is authenticated with OAuth).
 * Announce on the `#flutter` IRC channel that you are doing a release ("revving engine").
 * Go to your `engine/src` directory.
 * Run `git pull --ff-only && gclient sync` to ensure you're at top-of-tree.
 * Update the version numbers in the `pubspec.yaml` files for `sky/packages/sky_engine` and `sky/packages/sky_services`.
 * Optional: Update the mojo_sdk dependency in the `pubspec.yaml` file for `sky/packages/sky_services`.
 * Run `gclient sync` to ensure that the edits to `pubspec.yaml` files are grammatically correct.
 * Review and land the changes in your tree (which should only be changes to `pubspec.yaml` files). Commit message can just be "rev engine".
 * Land a change in the [buildbot repository](https://github.com/flutter/buildbot) to update the contents of the [REVISION file](https://github.com/flutter/buildbot/blob/master/REVISION) to match the git hash that you just landed. Landing this change will kick the buildbot to upload a number of binaries to Google cloud storage.
 * Run `git clean -f -d` from the root of your repository. (Warning: This may delete files. Run `git clean -n -d` to figure out which ones.)
 * Run `git pull --ff-only && gclient sync` to ensure you're at top-of-tree again (since you just committed a change).
 * Run `git status` to verify that git reports `Your branch is up-to-date` and `nothing to commit, working directory clean`.
 * Wait for the buildbot to complete successfully. You can monitor the buildbot's progress on its [Travis status page](https://travis-ci.org/flutter/buildbot). This currently usually takes around 38 minutes, but can take longer (e.g. if one of the build bots gets dequeued half-way through a run). If you want to save some time later, while you wait you can precompile the engine for Android and Linux by running this command:
    * `sky/tools/gn --android --release && ninja -C out/android_Release :dist && sky/tools/gn --release && ninja -C out/Release :dist`
 * Wait and verify that the [iOS Buildbot](http://208.52.189.105:8010/waterfall) has successfully uploaded artifacts for the engine rev.
   * If successful, the bot uploads build artifacts to https://storage.googleapis.com/flutter_infra/flutter/ENGINE_REVISION_HERE/ios/FlutterXcode.zip. If you can access that, you are good to go.
   * The bot may have skipped over the specific revision. Force a build for that particular revision.
 * Run `./sky/tools/release_engine.py --revision XXXXXXXX` from the root of your repository, where `XXXXXXXX` is the git revision you wrote into the `REVISION` file on the buildbot. Specifying this revision here ensures that you release a consistent set of build products. This script will build the entire engine in two configurations, and so will take a while. Once the build is done, the script will upload some binaries to cloud storage and publish the `sky_engine` and `sky_services` packages.
 * Now roll the engine dependency in the flutter/flutter repository by updating [this pubspec.yaml](https://github.com/flutter/flutter/blob/master/packages/flutter/pubspec.yaml) to point to 
the version you just shipped.  To see the new pub packages, run `./dev/update_packages.dart`.
 * Update the Dart dependency in [the flutter repo](https://github.com/flutter/flutter/tree/master/bin/cache/dart-sdk.version) to match the version number in [the engine repo](https://github.com/flutter/engine/blob/master/tools/dart/update.py).
 * Update the engine version in [config.yaml](https://github.com/flutter/firebase-dart/blob/master/lib/config.yaml) for firebase-dart. (This is a temporary workaround until mojoms can move into the firebase-dart project.)
 * Announce to `#flutter` that you have finished.

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`