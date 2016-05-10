**Warning: Buildbots are being updated to recognize the runtime modes. Till those changes land, please don't update the engine revision. iOS builds may be green but broken. Verify with @chinmaygarde before updating or wait for this notice to go away.**

 1. Pick [a revision](https://github.com/flutter/engine/commits/master) (i.e., git hash in this repository) to release. The revision must have been green on the Linux Engine and Mac Engine bots on [the waterfall](https://build.chromium.org/p/client.flutter/waterfall).
 2. Land a pull request in flutter.git that updates [engine.version](https://github.com/flutter/flutter/blob/master/bin/cache/engine.version) to that git hash.  As with all pull requests, you should wait for Travis to give you a green light before landing.
 3. There is no step 3.
