The originally Google-internal instructions can be found [here](https://docs.google.com/document/d/1qm8Vvyz8Mngw6EsSg4FELQ7FOegjBJ5Itg9OBJGN5JM/edit).  Those should be replaced by this page.

This guide assumes you have a [copy of the sky_engine repository](https://github.com/domokit/sky_engine/blob/master/CONTRIBUTING.md) and have installed the XCode developer tools.

# iOS Simulator

The simulator is much easier to use since it does not require a Apple Developer Account.

- From your sky_engine/src directory, run:

  - `sky/tools/gn --ios --simulator `

  - `ninja -C out/ios_sim_Debug` (Add `-j 512` etc if Google-internal and using GOMA.)

- We need to launch `sky_server` with the correct paths. You may want to do this in a separate tab to keep it running:

  - `sky/tools/skygo/mac/sky_server -p=8080 -v=true . out/ios_sim_Debug/gen/dart-pkg/packages/`

- Start the iOS simulator (`cmd+space iOS Simulator` works, or launch it from Xcode by running an iOS app project). ([bug](https://github.com/domokit/sky_engine/issues/262))

- To launch:
  - `build/config/ios/ios_sim.py -p out/ios_sim_Debug/Sky.app -s localhost:8080 -t sky/sdk/example/stocks/lib/main.dart debug`
  - The `-s` and `-t` flags are optional. They default to `localhost:8080` and `sky/sdk/example/demo_launcher/lib/main.dart`, respectively.
  - The final argument can be 'launch', 'debug' or 'install'.
  - 'debug' launches inside [lldb](http://lldb.llvm.org/tutorial.html). Press `c` to continue.

- Log messages are output to the Console app ([bug](https://github.com/domokit/sky_engine/issues/257)).  You can open up the current Console logs directly from the iOS Simulator by selecting "Open System Log..." from the "Debug" menu.  Note that the logfile used may change between app launches, so if you don't see the log updating in Console, try closing the Console window and relaunching from the iOS Simulator.


# iOS Device

## Preparing your Mac for Code Signing
 - Open Xcode, select Xcode -> Preferences…
 - Select the Accounts tab
 - Add your Apple ID
 - Try running a sample application on the device to make sure it is provisioned
 - Verify by running the following in a terminal
   - `xcrun security find-identity -v -p codesigning`
   - Make sure you see an entry for iPhone Distribution and iPhone Developer

## Device Builds
 - `sky/tools/gn --ios`
 - `ninja -C out/ios_Debug`

# Launching & Debugging on Device
 - Open Xcode, select Window -> Devices
 - Select your connected device from the devices menu
 - Drag the app into the "Installed Apps" list
 - It should appear in your device. Launch and hope you don’t experience rapid unscheduled disassembly
 - To connect to the debugger, open a sample project and select Debug -> Attach to Process -> By Process Identifier (PID) or Name
 - Make sure the application has not launched before doing this
 - In the "PID or Process Name" field, type in "Sky" and click Attach
 - The first time you attach to the debugger, your backtraces will not be symbolicated. You will need to create a target for LLDB
 - `target create --no-dependents --arch aarch64 <path_to_Sky.app>/Sky`
 - Re-launch and re-attach to the debugger

@chinmaygarde says this process will suck-less soon.
