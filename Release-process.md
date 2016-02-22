Engine
------

 1. Pick a revision (i.e., git hash in this repository) to release. The revision must have been green on the Linux Engine and Mac Engine bots on [the waterfall](https://build.chromium.org/p/client.flutter/waterfall).
 2. Land a pull request in flutter.git that updates [engine.version](https://github.com/flutter/flutter/blob/master/bin/cache/engine.version) to that git hash.  As with all pull requests, you should wait for Travis to give you a green light before landing.
 3. There is no step 3.

Material Design Icons
---------------------

We update the `material_design_icons` package only when we pull in new versions of the icons from the [upstream repository](https://github.com/google/material-design-icons). To release a new version of the package:

 - `cd sky/packages/material_design_icons`
 - `pub publish`