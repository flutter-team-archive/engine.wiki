We refer to this as "rolling the engine".

 1. Pick [a revision](https://github.com/flutter/engine/commits/master) (i.e., git hash in this repository) to release. The revision must have been green on the Linux Engine, Windows Engine, and Mac Engine bots on [the waterfall](https://build.chromium.org/p/client.flutter/waterfall). Those bots create the artifacts that are necessary to use this revision of the engine.
 2. Propose a pull request in flutter.git that updates [engine.version](https://github.com/flutter/flutter/blob/master/bin/internal/engine.version) to that git hash. As with all pull requests, you should wait for an LGTM from a Flutter team member and for all pre-commit checks to give you a green light before landing. Please include a list of what engine changes are being rolled, if possible (e.g. all the PR numbers and titles since the last roll) — see below.
 3. Land your change.
 4. Watch the [build status dashboard](https://flutter-dashboard.appspot.com/build.html) to make sure no tests fail. The entire row for your commit should go green. If anything goes red, revert your commit, then work with the people who contributed to the engine repo since the last engine roll to find out why.

It's good practice to describe the changes since the last roll in your commit message, for example using this little Bash function:

```bash
flutter_engine_roll_desc() {
  git rev-list $1..$2 --pretty=oneline|\
      sed -E 's:^([0-9a-f]{7})[^ ]+ (.*)$:flutter/engine@\1 \2:'|\
      sed -E 's: \(#[0-9]+\)$::'
}
```
