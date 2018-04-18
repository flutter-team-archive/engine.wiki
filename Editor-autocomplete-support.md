[cquery](https://github.com/cquery-project/cquery) is a highly scalable C/C++/Objective-C language server that supports IDE features like go-to-definition, call hierarchy, autocomplete, find reference etc that works reasonably well with our engine repo. 

It [supports](https://github.com/cquery-project/cquery/wiki/Editor-configuration) editors like VSCode, emacs, vim etc. 

To set up:
1. Install cquery
    1. `brew install --HEAD cquery` on osx or
    1. [Build from source](https://github.com/cquery-project/cquery/wiki/Getting-started)
1. Generate compile_commands.json which our GN tool already does such as via `src/flutter/tools/gn --ios --unoptimized` 
1. Install an editor extension such as [VSCode-cquery](https://marketplace.visualstudio.com/items?itemName=cquery-project.cquery)
    1. VSCode-query requires the compile_commands.json to be at the project root. Copy or symlink `src/out/compile_commands.json` to `src/` or `src/flutter`.
    1. VSCode-query also requires the cquery binary location to be specified in your user settings. Depending on how you installed it, likely at somewhere around:
        ```
        "cquery.launch.workingDirectory": "/usr/local/",
        "cquery.launch.command": "bin/cquery",
        ```

![](https://media.giphy.com/media/xjIrToRDVvMPvjkBcl/giphy.gif)
