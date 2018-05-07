As of [flutter/flutter@de332ec](https://github.com/flutter/flutter/commit/de332ec78292c2d79fdb76034328f902c9087ee9), `flutter create` creates projects that generate universal (armv7, arm64) iOS binaries by default.

## Updating an existing project

To update an existing arm64-only project to generate universal binaries for iOS, take the following steps.

First, reset the build architecture to the default value (universal binary):
1. Open your project's `ios/Runner.xcodeworkspace`.
1. In the project navigator sidebar, select the *Runner* project.
1. In the sidebar in the main view, select the *Runner* target.
1. Select the *Build Settings* tab.
1. Select the *Architectures* setting and press the backspace key to reset to the default value. It should now read `Standard architectures - $(ARCHS_STANDARD)`.

![Update Architectures setting](https://snag.gy/kYDXPJ.jpg)

Second, eliminate the restriction to only run on arm64 devices in the two plists in your project:
1. In the project navigator sidebar, select and expand the *Runner* project.
1. In the `Flutter` folder, select `AppFrameworkInfo.plist`.
1. Expand the *Required device capabilities* key. Eliminate the item with the value `arm64`. If there are no more items under the *Required device capabilities* key, delete the key.
1. In the `Runner` folder, select `Info.plist`.
1. Expand the *Required device capabilities* key. Eliminate the item with the value `arm64`. If there are no more items under the *Required device capabilities* key, delete the key.
![Update plist settings](https://snag.gy/AI58xV.jpg)

Finally build and run your project on an armv7 device:
```
flutter run -d My32BitDevice --release
```

If you experience any CocoaPods-related errors, it may be helpful to run `pod install` in the `ios` directory of your project:
```
cd ios; pod install; cd ..
```