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

* `lib/` - helper functions: INI parsing, configuration, project iteration and filtering, path checks and running jobs in parallel.
* `commands/` - one file per command.  Each calls `commandAdd NAME FUNCTION` and defines `FUNCTIONHelp` for `gg help`.
* `lib/min-version-check` - stops with a message when the [gg] loader is too old.


Development
-----------

The tests are plain Bash scripts that use throwaway git repositories in a temporary folder (also used as `HOME`), so they never use the network or touch your settings.  They need a [gg] checkout next to this one for the loader.

    git clone https://github.com/fidian/gg.git ../gg
    test/run

Set `GG_LOADER` to use a `gg` loader somewhere else.  GitHub Actions runs the tests on Bash 3.2 and the latest Bash, along with [ShellCheck](https://www.shellcheck.net/).


License
-------

This project is licensed under an MIT license with non-advertising and acknowledgment clauses.  See [LICENSE.md](LICENSE.md).


[gg]: https://github.com/fidian/gg
[manifest]: doc/manifest.md
