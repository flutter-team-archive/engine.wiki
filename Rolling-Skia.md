Selecting a build
-----------------

Open [the Skia status page](https://status.skia.org/repo/skia?commit_label=author&filter=interesting).

* Make sure the tree is open (look at the Status bar at the top).

* Make sure all the rolls are green in the AutoRollers box on the left.

* Choose the oldest good roll among all the rollers by looking at the labels next to each commit in the list.

* If you're not sure, contact the build sheriff mentioned in the Rotations section at the bottom left.

![](http://junkyard.damowmow.com/588)

Rolling Skia
------------

Skia must be rolled in the Flutter as well as Fuchsia build roots. So make sure you follow all directions to setup development for both the [Flutter Engine](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) and [Fuchsia](https://fuchsia.googlesource.com/docs/+/master/getting_started.md).

1. Update the Skia dependency in **flutter/DEPS**.
1. Run **flutter/travis/licenses.sh** to update the licenses
1. **gclient sync** new dependencies and update existing call sites to match new API.
1. Land the change on **flutter/engine**. The default Fuchsia target is now broken.
1. Switch to the Fuchsia build root and perform a **jiri update**.
1. Update **manifest/userspace** with the same Skia SHA specified in **flutter/DEPS**.
1. Do not perform a **jiri update** as this does not respect the the SHA specified in **manifest/userspace** yet. Instead, check out that SHA in **third_party/skia** manually.
1. Do not perform a **jiri update** till all patches have landed.
1. Update all call sites in Fuchsia, there are usually some instances in Mozart.
1. Make sure a sample build works. I usually try **netruncmd : "@ bootstrap launch flutter_gallery"**.
1. Submit patches in all affected Fuchsia repositories and land the same.
1. After landing, perform **jiri update** and check that dependencies were updated.

Debugging a regression
----------------------

If a performance regression is detected by the benchmarks after an [engine roll](https://github.com/flutter/engine/wiki/Release-process) that contains a Skia roll, you can try to bisect the engine and skia commits to find the problem.

You will need a [Flutter engine repository](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) and a [Flutter framework repository](https://github.com/flutter/flutter/blob/master/CONTRIBUTING.md). The benchmarks are in the framework repository.

To run a benchmark, follow the description for [local runs of the device lab](https://github.com/flutter/flutter/blob/master/dev/devicelab/README.md). For now, you will need to patch the `flutter()` function in [dev/devicelab/lib/framework/utils.dart](https://github.com/flutter/flutter/blob/master/dev/devicelab/lib/framework/utils.dart) to add the `--local-engine` flag to the flutter command line, as described in the [engine documentation](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md#general).

For example:
```dart
  final List<String> args = <String>['--local-engine', 'android_profile', command]
    ..addAll(options);
```

The benchmarks can be seen [on the cocoon dashboard](https://flutter-dashboard.appspot.com/benchmarks.html) (unfortunately this requires Google authentication, sorry).