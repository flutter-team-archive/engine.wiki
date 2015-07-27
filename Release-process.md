Setup
-----

- Install Google API client library:
  - [https://developers.google.com/api-client-library/python/start/installation](https://developers.google.com/api-client-library/python/start/installation)

Release
-------

- `./sky/tools/roll_versions.py`
- `./sky/tools/big_red_button.py`

Sky Demo
--------

- (optional) Add release notes to SkyDemo:
  - `vi sky/sdk/example/demo_launcher/apk/release_notes/0.0.20.txt`
  - `git add sky/sdk/example/demo_launcher/apk/release_notes/0.0.20.txt`
  - `git commit -a`
  - `git push upstream HEAD:master`
- `ninja -C out/android_Release`
- `./sky/tools/publish_apk.py org.domokit.sky.demo out/android_Release/apks/SkyDemo.apk sky/sdk/example/demo_launcher/apk/release_notes/0.0.20.txt`

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`
