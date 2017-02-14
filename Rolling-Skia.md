Skia must be rolled in the Flutter as well as Fuchsia build roots. So make sure you follow all directions to setup development for both the [Flutter Engine](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) and [Fuchsia](https://fuchsia.googlesource.com/docs/+/master/getting_started.md).

* Update the Skia dependency in **flutter/DEPS**.
* **gclient sync** new dependencies and update existing call sites to match new API.
* Land the change on **flutter/engine**. The default Fuchsia target is now broken.
* Switch to the Fuchsia build root and perform a **jiri update**.
* Update **manifest/userspace** with the same Skia SHA specified in **flutter/DEPS**.
* Do not perform a **jiri update** as this does not respect the the SHA specified in **manifest/userspace** yet. Instead, check out that SHA in **third_party/skia** manually.
* Do not perform a **jiri update** till all patches have landed.
* Update all call sites in Fuchsia, there are usually some instances in Mozart.
* Make sure a sample build works. I usually try **netruncmd : "@ bootstrap launch flutter_gallery"**.
* Submit patches in all affected Fuchsia repositories and land the same.
* After landing, perform **jiri update** and check that dependencies were updated.
