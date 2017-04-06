We should build a tool to do this, but for now I'm writing down the manual process.

## Get the symbols
1. Get the Flutter Framework or Flutter Engine revision from the report.  If you have the Engine revision, skip to step 3.
2. Get the Engine revision from the Framework (this could be automated).  https://github.com/flutter/flutter/blob/master/bin/internal/engine.version is the file which contains the information.  Substitute the framework hash for `master` in that url.
3. With the full engine revision (e.g. cea5ed2b9be42a981eac762af3664e4a17d0a53f) , you can now get the proper symbol files. https://console.cloud.google.com/storage/browser/flutter_infra/flutter/cea5ed2b9be42a981eac762af3664e4a17d0a53f.
The symbols for android-arm are at https://storage.cloud.google.com/flutter_infra/flutter/cea5ed2b9be42a981eac762af3664e4a17d0a53f/android-arm/symbols.zip (note the download link uses storage. not console.).

## Symbolicate
1. Once you have the symbols zip, now you can use atos.  For example, from this stack (from https://github.com/flutter/flutter/issues/6901)
```
                         F  backtrace:
                         F  #00 pc 00015584  <unknown>
                         F  #01 pc 000152f4  <unknown>
```
2.  Then the question is to use the correct addr2line from your NDK.  However it's not working for me at this instant.  It should be:
`/Users/eseidel/Library/Android/sdk/ndk-bundle//toolchains/arm-linux-androideabi-4.9/prebuilt/darwin-x86_64/bin/arm-linux-androideabi-addr2line -e libsky_shell.so 00015584 000152f4`
I've had this work in other bugs (https://github.com/flutter/flutter/issues/4930, https://github.com/flutter/flutter/issues/490) will need to figure out what's going wrong.

**I was successful at using ~/Library/Android/sdk/ndk-bundle/ndk-stack to symbolicate in https://github.com/flutter/flutter/issues/7182.**

ndk-stack appears to require having the leading `*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***` line to trigger doing anything.


### Expanding Git Revisions
There must be a better way, but for now I go to a commit page with the short commit as the last fragment of the URL:
(e.g. https://github.com/flutter/flutter/commit/9cb914df1) and then find the full revision on the page.
Same for Engine (e.g. https://github.com/flutter/engine/commit/2a13567).


## Symbolicating local builds

If you have made your own builds, you can use ndk-stack directly:

```
# dev/engine is where your engine's .gclient file is
# android_debug_unopt is whatever build of your engine you are using
adb logcat | ./dev/engine/src/third_party/android_tools/ndk/prebuilt/linux-x86_64/bin/ndk-stack -sym dev/engine/src/out/android_debug_unopt
```