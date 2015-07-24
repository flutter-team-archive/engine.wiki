# Android

First check 'adb logcat' to determine if it's Dart, Java or C++ crashing.
 - Dart: A stack-trace will appear with line numbers.
 - Java: A stack-trace will appear with line numbers.
 - C++: You'll need an android_Debug build to proceed further.
  - `./sky/tools/shelldb print_crash` should symblicate for you.  If it fails, file a bug and then try manually:
  - `adb logcat -d | ./mojo/devtools/common/android_stack_parser/stack --symbols-dir=out/android_Debug`