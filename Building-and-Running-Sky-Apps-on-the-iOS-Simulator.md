The originally Google-internal instructions can be found [here](https://docs.google.com/document/d/1qm8Vvyz8Mngw6EsSg4FELQ7FOegjBJ5Itg9OBJGN5JM/edit).  Those should be replaced by this page.

This guide assumes you have a [copy of the sky_engine repository](https://github.com/domokit/sky_engine/blob/master/CONTRIBUTING.md) and have installed the XCode developer tools.

To get started running Sky apps on the iOS Simlator:

- From your sky_engine/src directory, run:

  - `sky/tools/gn --ios --simulator `

  - `ninja -C out/ios_sim_Debug` (Add `-j 512` etc if Google-internal and using GOMA.)

- We need to launch `sky_server` with the correct paths. You may want to do this in a separate tab to keep it running:

  - `sky/tools/skygo/mac/sky_server -p=8080 -v=true . out/ios_sim_Debug/gen/dart-pkg/packages/`

- Sky on iOS [doesn't yet support](https://github.com/domokit/sky_engine/issues/251) dynamically setting the Sky app to run, so you have to specify the `sky_server` path you want to launch in the `sky/shell/ios/Info.plist` file. Find the key `org.domokit.sky.load_url` and set the value to the sky_server URL of the app you would like to run, for example `http://localhost:8080/sky/sdk/example/stocks/lib/main.dart`.

- Start the iOS simulator (`cmd+space iOS Simulator` works, or launch it from Xcode by running an iOS app project).

- Unfortunately Sky on iOS currently [only runs inside the debugger](https://github.com/domokit/sky_engine/issues/256). To launch:

  - `build/config/ios/ios_sim.py -p out/ios_sim_Debug/Sky.app debug`

- Note that this uses [lldb](http://lldb.llvm.org/tutorial.html). Press `c` to continue.

- Log messages are output to the Console app ([bug](https://github.com/domokit/sky_engine/issues/257)).  You can open up the current Console logs directly from the iOS Simulator by selecting "Open System Log..." from the "Debug" menu.  Note that the logfile used may change between app launches, so if you don't see the log updating in Console, try closing the Console window and relaunching from the iOS Simulator.