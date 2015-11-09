### Setup

Flutter applications can be profiled using `Instruments` or `OpenGL ES Frame Debugger` in `Xcode`.

By default, `GN + Ninja` will generate a fully code-signed iOS binary ready to be deployed onto the device. This does not require `Xcode` at all. However, using the frame debugger does require `Xcode` and it is often easier to connect to `Instruments` from the same. To facilitate this, any target built for iOS also generates an `Xcode` project harness. These projects are present in the `out` directory at `<project_name>_xcode/Harness.xcodeproj`. Launch the project for the application you want to profile in `Xcode`.

### Capture a GPU frame:
* Run the application from `Xcode`.
* When the application is rendering a scene you want to profile in the `OpenGL ES Frame Debugger`, click `Debug -> Capture GPU Frame`.
 * This captures the next frame rendered by the application. If the application is not rendering, you will have to force a frame somehow.

### Profile in Instruments
* Instead of running the application normally, click `Product -> Profile`
* Select the `Instruments` template and click the Record button to start a fresh profile.

### Notes
* `Xcode` does **NOT** build the actual Flutter application. That is still built by `Ninja`. So the application can only be profiled or traced on a device or simulator variant specified to `GN`.
* Again, since `Xcode` does not build the Flutter application, any changes to the native codebase will require an explicit `Ninja` invocation to build the updated codebase.
* The first time the application is built in `Xcode` (or after a `ninja` invocation), the `dSYM` file needs to be regenerated so that the OpenGL traces and Instruments profiles can be correctly symbolicated. This takes some time (~10 seconds). This should only happen once.