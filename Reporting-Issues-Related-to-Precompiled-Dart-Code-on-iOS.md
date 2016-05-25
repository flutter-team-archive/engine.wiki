These notes are for members of the Flutter team handling crashes in AOT Dart code on iOS. If you're seeing a crash in AOT (`--release` or `--profile`) builds but aren't up to compiling your own engine, then please disregard these steps and just [file a bug](https://github.com/flutter/flutter/issues/new) for us to deal with. Thanks!

* Prepare a reduced test case.
* Compile the engine in profile mode and disable optimizations for symbolicated traces.
  * `sky/tools/gn --ios --unopt --runtime-mode profile; ninja -C out/ios_profile_unopt -j800`.
* Launch the application via the Xcode project and make it crash in the debugger.
* Create a new ticket on [dart-lang/sdk](https://github.com/dart-lang/sdk/issues/new).
* Dump the register state and paste it into the ticket.
  * In `lldb`, `register read`.
* Copy the backtrace and paste it into the ticket.
  * In `lldb`, `thread backtrace`. Assumes you are on the thread that crashed. If not, `thread select n`.
* Disassemble the last frame and paste it into the ticket.
  * In `lldb`, `frame select 0` then `disassemble --frame`.
* Disassemble using the `gen_snapshot` and paste the function into the ticket for more detailed information.
  * In the backtrace, look for the name of the precompiled function that caused the crash.
  * Open `SnapshotterInvoke` from Xcode and to the `RunCommand ... Snapshotter` call, add the `--disassemble` flags.
  * Modify the `RunCommand` function to dump to a file.
  * Build again. The results should end up in the file.
  * Look for the function name (by substring match) in this file and copy out that information to the ticket.
* Ping someone on dart-lang/sdk.