As in Xcode10, The i386 architecture is deprecated for macOS. So you might fail when building flutter engine for armv7/armeabi-v7a with ninja.

## Error when using ninja to build flutter engine for armv7/armeabi-v7a

![iOS ARMv7](https://user-images.githubusercontent.com/817851/45751101-e7a54980-bc43-11e8-833f-b6458c9a4762.png)

![Android armeabi-v7a](https://user-images.githubusercontent.com/817851/45751099-e70cb300-bc43-11e8-97fa-a877dff5449d.png)

## Why?
As mentioned above, in MacOSX10.14.sdk(built-in in Xcode10), libraries like CoreFoundation contains only x86_64 arch. Whey we want to build a gen_snapshot with i386, symbols it referenced will be undefined.

## How to solve this problem?

You'll need to get the MacOS 10.13 SDK from Xcode 9.x, which can be obtained from [Apple](https://developer.apple.com/download/more/).  You can extract the SDK components from the .xip file.

Uncompress the sdk into /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs and name the sdk to "MacOSX10.13.sdk" as below:

![Uncompressed sdk in Xcode10](https://user-images.githubusercontent.com/817851/45752211-47512400-bc47-11e8-88fe-b738ac53831f.png)

To check if the logic is fine, run command below:
```
python your-flutter-engine-path/engine/src/build/mac/find_sdk.py 10.12
```

When find_sdk.py return 10.13, the ninja build will succeed for gen_snapshot(i386),Flutter.framework(ARMv7) and libflutter.so(armeabi-v7a).