# Android

First check `adb logcat` to determine if it's Dart, Java or C++ crashing.
 - Dart: A stack-trace will appear with line numbers.
 - Java: A stack-trace will appear with line numbers.
 - C++: You'll need an android_Debug build to proceed further.
  - `./sky/tools/shelldb print_crash` should know how to dump the `adb logcat` and run `android_stack_parser` for you.  If it fails (file a bug and) try manually:
  - Start by saving off the adb logcat output: `adb logcat -d > crash.txt`
  - `cat crash.txt | ./mojo/devtools/common/android_stack_parser/stack --symbols-dir=out/android_Debug`
    - Note: this output will not include "ASSERT" or log output, check your saved `adb logcat` output for those.

If its not obvious from the logcat what caused the crash, you can launch in a debugger. Again, shelldb should help with this:
 - `./sky/tools/shelldb start out/android_Debug your/fancy/app.dart --gdb`
 - `./sky/tools/shelldb gdb_attach`

Once you have a stack trace, please file a bug.