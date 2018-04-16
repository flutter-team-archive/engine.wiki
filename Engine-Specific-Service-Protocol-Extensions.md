The Flutter engine adds several extensions to the [Dart VM Service Protocol](https://github.com/dart-lang/sdk/blob/master/runtime/vm/service/service.md). The Flutter Engine specific extensions are documented here. Applications may also choose to register their [own extensions](https://api.dartlang.org/stable/1.24.3/dart-developer/registerExtension.html).

# List Views

## Method Name

__flutter.listViews_

## Description

Tooling requests this very early in the application lifecycle to ask for the details of the root isolate.

## Request

No arguments

## Response
```
{
  "type": "FlutterViewList",
  "views": [
    {
      "type": "FlutterView",
      "id": "_flutterView/0x1066096d8",
      "isolate": {
        "type": "@Isolate",
        "fixedId": true,
        "id": "isolates/453229818",
        "name": "main.dart$main-453229818",
        "number": 453229818
      }
    }
  ]
}
```

# Run In View (a.k.a Cold Reload, Cold Restart, Restart, Capital "R" Reload, Not-Hot Reload...)

## Method Name

__flutter.runInView_

## Description

The IDE has requested (or the user pressed ‘R’ from the ‘flutter run’ interactive console) a cold reload. For example, this happens when the user presses the green play button.

Used to "cold reload" a running application where the shell (along with the platform view and its rasterizer bindings) remains the same but the root isolate is torn down and restarted with the new configuration. Only used in the development workflow.

## Request

4 Arguments

```
viewId = _flutterView/0x14ba08c68
mainScript = /path/to/application/lib/main.dart
packagesFile = /path/to/application/.packages
assetDirectory = /path/to/application/build/flutter_assets
```

## Response

```
{
  "type": "Success",
  "view": {
    "type": "FlutterView",
    "id": "_flutterView/0x104e0ab58",
    "isolate": {
      "type": "@Isolate",
      "fixedId": true,
      "id": "isolates/1056589762",
      "name": "main.dart$main-1056589762",
      "number": 1056589762
    }
  }
}
```

**Note**: The object in the **view** key is constructed in the same way as the views in the **List Views** method.

# Flush UI Thread Tasks

## Method Name

__flutter.flushUIThreadTasks_

## Description

Does nothing but waits for all pending tasks on the UI thread to be completed before returning success to the service protocol caller.

## Request

No arguments

## Response

```
{"type":"Success"}
```

# Screenshot View as PNG

## Method Name

__flutter.screenshot_

## Descriptions

Get the screenshot as PNG of a random Flutter view on the device.

## Request

No arguments.

## Response

```
{
  "type": "Screenshot",
  "screenshot": "<base64_data>"
}
```

# Screenshot Skia Picture

## Method Name

__flutter.screenshotSkp_

## Description

Get the Skia SKP of a random Flutter view on the device.

## Request

No arguments.

## Response

```
{
  "type": "ScreenshotSkp",
  "skp": "<base64_data>"
}
```

# Update Asset Bundle Path

## Method Name

__flutter.setAssetBundlePath_

## Description

In case of a hot-reload, the service protocol handles source code updates. However, there may be changes to assets. The DevFS updates assets in an separate directory that needs to be used by the engine.

## Request

2 Arguments:

```
viewId = _flutterView/0x15bf057f8
assetDirectory = /path/to/flutter_assets
```

## Response

```
{
  "type": "Success",
  "view": {
    "type": "FlutterView",
    "id": "_flutterView/0x104e0ab58",
    "isolate": {
      "type": "@Isolate",
      "fixedId": true,
      "id": "isolates/1056589762",
      "name": "main.dart$main-1056589762",
      "number": 1056589762
    }
  }
}
```

**Note**: The object in the **view** key is constructed in the same way as the views in the **List Views** method.
