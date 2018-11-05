When you build the engine for Android, the `--android-cpu=arm` targets `armeabi-v7a`, not `armeabi`.
    
## Compiling `libflutter.so` for armeabi

1. Edit `$ENGINE_HOME/src/build/config/arm.gni`

   ![Edit arm.gni](https://user-images.githubusercontent.com/817851/46179898-1c726a00-c2f0-11e8-9d32-9e9622cfc1cf.png)

   This will result in an armeabi build configuration when specified arm for android

2. Edit `$ENGINE_HOME/src/build/config/compiler/BUILD.gn`

   ![Edit BUILD.gn](https://user-images.githubusercontent.com/817851/45918117-7c15e300-beb4-11e8-9326-c5f9a148f0f0.png)

   This modification will solve the undefined symbol error as below:

   ![Link error when atomic library not linked](https://user-images.githubusercontent.com/817851/45918144-ff373900-beb4-11e8-96e2-68c08e54af8c.png)

3. Edit `$ENGINE_HOME/src/third_party/dart/runtime/vm/signal_handler.h`

   See also
[issue 22172 (non-ASM statement in naked function is not supported when building for armeabi)](https://github.com/flutter/flutter/issues/22172).

   Consider applying the [non-ASM statement patch](https://dart-review.googlesource.com/c/sdk/+/76021/3/runtime/vm/signal_handler.h).

4. Edit `$ENGINE_HOME/src/third_party/skia/BUILD.gn`

   ![Remove neon related code](https://user-images.githubusercontent.com/817851/46179988-72471200-c2f0-11e8-85eb-ff9eafeb7930.png).

   Visit [NEON support works with the armeabi-v7a and arm64-v8a](https://developer.android.com/ndk/guides/cpu-arm-neon) for more details.

5. Edit `$ENGINE_HOME/src/third_party/skia/gn/BUILDCONFIG.gn`

   ![armeabi instead of armeabi-v7a](https://user-images.githubusercontent.com/817851/46180048-b3d7bd00-c2f0-11e8-94a6-4861f8a3c3ee.png)

6. Edit `$ENGINE_HOME/src/third_party/android_tools/ndk`

   As in NDK (v17 and above), there is no armeabi library provided. So download NDK 16.1.4479499 and replace the one used by default for the Flutter engine. Please make sure the armeabi libraries exists as below:
    
   ![armeabi libraries](https://user-images.githubusercontent.com/817851/45918410-25f76e80-beb9-11e8-8b9c-bd8730c94cb5.png)
