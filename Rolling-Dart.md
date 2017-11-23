1.  Follow [Contributing.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) to get a flutter/engine checkout.  Make sure it's up to date (`git pull --rebase && gclient sync`).
2.  Select a target Dart revision, typically use the latest revision:
https://github.com/dart-lang/sdk/commits/master
Or if reasonably current, the latest release tag:
https://github.com/dart-lang/sdk/releases
3. Update flutter/engine/DEPS to match:
https://github.com/flutter/engine/blob/master/DEPS#L26
As well as all dart depedent DEPS using the values in the corresponding `dart/sdk/DEPS` file, you can read its contents using this link pattern: `https://github.com/dart-lang/sdk/blob/$DART_REVISION/DEPS`.
4.  Build the engine, following the normal [Contributing.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) instructions.
5.  Post the pull request, wait for Travis to roll green.
6.  Ideally also update flutter/flutter[roll flutter/flutter's engine revision](https://github.com/flutter/engine/wiki/Release-process).
6.  Ideally also update the Dart SDK in flutter/flutter, by updating [`dart-sdk.version`](https://github.com/flutter/flutter/blob/master/bin/internal/dart-sdk.version) to the closest matching Dart SDK stable or dev build.
