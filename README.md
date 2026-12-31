GG Core
=======

This is the bulk of the files that are necessary for [gg] to run.  They include all of the additional commands that are present for any initialized set of repositories.

A group of repositories will be cloned with [gg] according to a [manifest].  That [manifest] is documented in this repository.

[![Test](https://github.com/fidian/gg-core/actions/workflows/test.yml/badge.svg)](https://github.com/fidian/gg-core/actions/workflows/test.yml)


Documentation
-------------

* [Getting started](doc/getting-started.md) - build your first Git Group.
* [Manifest](doc/manifest.md) - the `manifest.ini` file that lists the repositories.
* [Configuration](doc/config.md) - config files and environment variables.
* [gg] - installing `gg` and the command reference.


How it works
------------

`gg init` clones this repository into `.gg/gg-core` of the group folder.  Every time `gg` runs, it sources each file in `lib/` and `commands/` that starts with `#!`, then loads the [manifest] and runs the command.  `gg sync` and `gg pull` update `.gg/gg-core` from this repository's `master` branch, so changes here reach every group the next time it is synchronized.

* `lib/` - helper functions: reading the manifest and configuration, project iteration and filtering, path checks, and entering a project's folder safely.
* `lib/bpm-libraries` - libraries from [bpm], built into one file (see [Development](#development)). It sorts before the other files in `lib/`, so the loader defines these functions first. gg-core uses [ini] to read the manifest and config files, [string] and [array] for tag lists, and [parallel] to run a command in many repositories at once.
* `commands/` - one file per command.  Each calls `commandAdd NAME FUNCTION` and defines `FUNCTIONHelp` for `gg help`.
* `lib/min-version-check` - stops with a message when the [gg] loader is too old.


Development
-----------

The tests are plain Bash scripts that use throwaway git repositories in a temporary folder (also used as `HOME`), so they never use the network or touch your settings.  They need a [gg] checkout next to this one for the loader.

    git clone https://github.com/fidian/gg.git ../gg
    test/run

Set `GG_LOADER` to use a `gg` loader somewhere else.  GitHub Actions runs the tests on Bash 3.2 and the latest Bash, along with [ShellCheck](https://www.shellcheck.net/).

### Libraries from bpm

gg-core uses libraries from [bpm], the Bash package manager, without needing bpm to run: they are listed in `bpm.ini` under `[dependencies]` and built into `lib/bpm-libraries`, which is committed.  `src/bpm-libraries` says which libraries go in; `bpm bundle` writes them, with their dependencies, into `lib/bpm-libraries` along with a header that lists each version and the SHA-256 of its download.

To update the libraries to the latest versions allowed by `bpm.ini`, or after changing `[dependencies]` or `src/bpm-libraries`:

    bpm bundle --update -o lib/bpm-libraries src/bpm-libraries
    test/run
    git add bpm.ini lib/bpm-libraries
    git commit

`bpm run build` runs the same `bpm bundle` with the libraries that are already installed in `bpm-modules/` (`bpm install` installs them).  Never edit `lib/bpm-libraries` by hand.  CI runs `bpm bundle --check`, which downloads the versions listed in the header of `lib/bpm-libraries`, verifies their SHA-256 and fails when `lib/bpm-libraries` is not what `bpm bundle` makes from them.  Newer releases don't make it fail; `bpm bundle --outdated -o lib/bpm-libraries src/bpm-libraries` lists them.  Groups get the libraries with gg-core when they run `gg sync` or `gg pull`, so keep `master` working at every push.


License
-------

This project is licensed under the [MIT License](LICENSE.md).


[bpm]: https://github.com/bpm-rocks/bpm
[gg]: https://github.com/fidian/gg
[manifest]: doc/manifest.md
[array]: https://github.com/bpm-rocks/array
[ini]: https://github.com/bpm-rocks/ini
[parallel]: https://github.com/bpm-rocks/parallel
[string]: https://github.com/bpm-rocks/string
