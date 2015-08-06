This guide assumes you have a [copy of the sky_engine repository](https://github.com/domokit/sky_engine/blob/master/CONTRIBUTING.md) and have installed [XCode](https://developer.apple.com/xcode/downloads/).

Sky on iOS/Mac is still *extremely* early stage.  We have [lots of bugs](https://github.com/domokit/sky_engine/labels/iOS).  But if you're extremely brave...

# Building

The iOS simulator and Mac desktop targets are much easier to get started with since you won't have to deal with code signing immediately.

- From your sky_engine/src directory, run:
  - For iOS Simulator: `sky/tools/gn --ios --simulator`
  - For iOS Device: `sky/tools/gn --ios`
  - For Mac Desktop: `sky/tools/gn` 
  - Note the folder generated for in the `out` directory. Pass this as an argument to the `ninja`
  - For example: `ninja -C out/ios_sim_Debug` (Add `-j 512` etc if Google-internal and using GOMA.)

- Certain applications can be run offline without the server setup described below.
  - `game_app.app` (Asteroids Demo) can be run directly by double clicking the Mac target product or deployed on the iOS simulator or device

- Launch the `sky_server` to serve Dart files and packages. You may want to do this in a separate tab to keep it running:
  - `cd sky/packages/workbench && ../../../third_party/dart-sdk/dart-sdk/bin/pub run sky_tools:sky_server 8080`

- Launch a Sky app in SkyShell:
  - `build/config/ios/ios_sim.py -p out/ios_sim_Debug/SkyShell.app -s localhost:8080 -t sky/packages/sky/example/stocks/lib/main.dart debug`
  - The `-s` and `-t` flags are optional. They default to `localhost:8080` and `sky/packages/sky/example/demo_launcher/lib/main.dart`, respectively.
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

# Launching & Debugging on Device
 - Install the [ios-deploy](https://github.com/phonegap/ios-deploy#installation) NPM module
 - `ios-deploy --bundle <path/to/game_app.app>` will launch the application on the device and connect it to the debugger

