## Caveats
* This workflow is only meant to test the viability the `armv7` AOT backend on iOS.
* Currently, there are no instructions to prepare fat Mach binaries containing `aarch64` variants.

## Build the engine with ARMv7 support
* Setup the engine using the [contributing guide](https://github.com/flutter/engine/blob/005212683c9cdc1c580b83aec70f25b4aba9872b/CONTRIBUTING.md).
* Configure GN: `./flutter/tools/gn --ios --runtime-mode profile  --unopt --ios-cpu=arm`
* Build: `ninja -C out/ios_profile_unopt_arm`
## Build, Package & Run the ARMv7 Variant of the Dart Application
* Connect your `armv7` device (or an `aarch64` device on < iOS 11).
  * iOS 11 will refuse to launch these builds.
* Ensure that the `FLUTTER_ENGINE` environment variable is set to the path to the `src` directory of your engine checkout.
* Run the application using the locally built engine: `flutter --local-engine ios_profile_unopt_arm run --profile`
* The command line invocation will fail because the Xcode project is configured to look for `aarch64` binaries.
* Launch the `Runner.xcworkspace` file in the `ios` directory.
* Set `TARGETS - Runner - Build Settings - Architecture` to armv7 as shown.
![TARGETS - Runner - Build Settings - Architecture](https://monosnap.com/file/pNMCf0eSRYk366btUY4yNFDMZmo51U.png)
* Repeat the same steps for all targets in the Pods workspace as shown.
![Pods](https://monosnap.com/file/NLyWioxtXHefzcvUe5rwEMNBhsGJDu.png)
* Remove the Thin Binary build phase from the Runner workspace as shown below. Our assets are already thin.
![Thin Binary](https://monosnap.com/file/5ZfHeRt6LfTE9zkvJIve2zwZGUQWAs.png)
* [This issue in the Dart SDK](https://github.com/dart-lang/sdk/issues/30879) needs to be fixed and landed before you can continue. Optionally, you can apply [this patch](https://dart-review.googlesource.com/c/sdk/+/8242) yourself and continue.
* Apply [this patch](https://gist.github.com/chinmaygarde/b5d0455ce497e9c0086fa8f0bc39a3ed) to the Flutter repository to ensure that the correct architecture application binary is prepared. (Also replace arm64 to armv7 in packages/flutter_tools/lib/src/ios/mac.dart)
* Hit Play in Xcode and wait for Xcode to launch the application on the device.
