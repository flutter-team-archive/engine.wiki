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
