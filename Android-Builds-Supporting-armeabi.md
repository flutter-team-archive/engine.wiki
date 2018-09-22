Now in official flutter repo, when you build the engine for android, the "--android-cpu=arm" means armeabi-v7a actually. However, there are still many applications use the armeabi libraries to support as many devices as possible. For example, qq from Tencent and taobao from Alibaba.
    
## How to compile an libflutter.so for armeabi?

### Fetch proper engine code and ensure that "gclient sync" runs successfully
Visit [CONTIBUTING.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) for more

### Edit engine-repo-path/src/build/config/arm.gni

![Edit arm.gni](https://user-images.githubusercontent.com/817851/45918097-48d35400-beb4-11e8-8664-9a7953b4fdb0.png)

This will result in a armeabi build configuration when specified arm

### Edit engine-repo-path/src/build/config/compiler/BUILD.gn

![Edit BUILD.gn](https://user-images.githubusercontent.com/817851/45918117-7c15e300-beb4-11e8-9326-c5f9a148f0f0.png)

This modification will solve the undefined symbol error as below:

![Link error when atomic library not linked](https://user-images.githubusercontent.com/817851/45918144-ff373900-beb4-11e8-96e2-68c08e54af8c.png)

### Edit engine-repo-path/src/third_party/dart/runtime/vm/signal_handler.h

![Edit signal_handler.h](https://user-images.githubusercontent.com/817851/45918208-0874d580-beb6-11e8-8caa-97b11ca08fb6.png)

This modification will avoid a "non-ASM statement in naked function is not supported" problem 

![non-ASM statement in naked function is not supported Error](https://user-images.githubusercontent.com/817851/45918232-78835b80-beb6-11e8-9a50-035761979af1.png)

This modification might be a bug.Visit 

[clang-error](https://stackoverflow.com/questions/47316611/clang-error-non-asm-statement-in-naked-function-is-not-supported)

[ARM-Function-Attributes](https://gcc.gnu.org/onlinedocs/gcc/ARM-Function-Attributes.html#ARM-Function-Attributes) 

for more.
Track this issue:
[non-ASM statement in naked function is not supported when building for armeabi](https://github.com/flutter/flutter/issues/22172)
and this part of the wiki may update as a result of this issue's update.

### Comment out the neon sources for armeabi
![Remove neon related code](https://user-images.githubusercontent.com/817851/45918566-7079ea80-bebb-11e8-9bc5-265402608082.png)
Visit [NEON support works with the armeabi-v7a and arm64-v8a](https://developer.android.com/ndk/guides/cpu-arm-neon) for more.
  
### Edit ndk support in engine-repo-path/src/third_party/dart/runtime/vm/signal_handler.h

As in ndk(17 and above), there is no armeabi library provided. So download a ndk(16.1.4479499) and replace the one flutter engine brings. Please make sure the armeabi libraries exists as below:
    
![armeabi libraries](https://user-images.githubusercontent.com/817851/45918410-25f76e80-beb9-11e8-8b9c-bd8730c94cb5.png)
    
### Why a wiki instead of code changes?

Now, from my point of view, the vast majority of android devices supports armeabi-v7a. If we change code to support armeabi, it might require many modifications. So I prefer a wiki so that those who must use an armeabi build can also know how to build. 