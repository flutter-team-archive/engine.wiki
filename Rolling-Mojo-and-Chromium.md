Rolling Mojo and Chromium
=========================

This page describes the process for rolling new versions of Mojo and Chromium into Sky.

Mojo
----

 - Update your Sky checkout to tip-of-tree.
 - In your Sky checkout, create a branch to work with: `git checkout upstream/master -tb roll_mojo`
 - Clean your Sky checkout (e.g., `git clean -fd`) such that `git status` reports `working directory clean`
 - Update your Mojo checkout to the revision you wish to roll into Sky.
 - Clean your Mojo checkout (e.g., `git clean -fd`) such that `git status` reports `working directory clean`.
 - `/path/to/sky_engine/src/sky/tools/roll/roll.py --dest-dir=/path/to/sky_engine/src --mojo-dir=/path/to/mojo/src`
 - The `roll.py` script will create a few commits in your branch that update the Mojo revision. We now need to validate that we didn't break anything:
    - `sky/tools/gn --debug`
    - `ninja -C out/Debug`
    - `sky/tools/test_sky --debug`
    - `sky/tools/gn --android`
    - `ninja -C out/android_Debug`
 - Once you are satisfied that your roll works, create a pull request and land the roll using the normal process for contributing code to Sky.

Chromium
--------

The process for rolling Chromium into Sky is similar to the process for rolling Mojo into Sky but is not yet documented completely.