GG Configuration Files
======================

Config settings for how `gg` operates can come from multiple locations, with the highest priority ones on top.

* Environment variables override everything.
* Project config (`.gg/config`).
* User config (`~/.ggconfig`).
* Auto detection and reasonable defaults.

The following lists all of the config settings that are used by `gg`.


`filter.tags`
-------------

* Environment: `GG_FILTER_TAGS`
* Config file: `filter.tags`
* Default: No filtering of projects.

Commands that operate across projects will see if this setting is set to a non-empty value. If it is, the pool of projects that get the operation are limited. If a project lists any tag that is in this list, that project is included in the operation.

The list can be comma or space separated. Each tag must match exactly; it is case sensitive. The filter will match a project if any of the project's tags match against any filter tag. When no project matches, `gg` says so; that is not an error.

`gg sync` and `gg pull` always update the manifest and gg-core (`.gg/manifest` and `.gg/gg-core`), so a filtered group still gets new projects. `gg status` and `gg run` leave these two out when there is a filter.

Example Manifest (omitting the remote and path):

    [project1]
    tags=yellow,red,blue,green

    [project2]
    tags=red,pink

    [project3]
    tags=yellow black orange

    [project4]
    tag=black
    tag=white

A project's tags come from all of its `tags=` and `tag=` lines (see the [manifest](manifest.md#tags)).

Examples:

    # Synchronizes project1 and project3
    GG_FILTER_TAGS=yellow gg sync

    # Synchronizes project1, project2 and project3
    GG_FILTER_TAGS="green pink orange" gg sync

    # Synchronizes project3 and project4
    GG_FILTER_TAGS=black,purple gg sync


`parallel.jobs`
---------------

* Environment: `GG_PARALLEL_JOBS`
* Config file: `parallel.jobs`
* Default: 1 per processor.
* Restrictions: A whole number, minimum of 1.  `auto` means one per processor.  Anything else is reported and 1 is used.

This controls how many `git` operations can execute simultaneously for commands like `sync` or `status`. If you have a lot of repositories, you might want to increase this number. gg passes it to the [parallel](https://github.com/bpm-rocks/parallel) library as `PARALLEL_JOBS`; setting `PARALLEL_JOBS` yourself has no effect.

Example `~/.ggconfig` or `.gg/config` (settings are listed before any `[section]` of the file; names are case sensitive, and when a setting is listed more than once the last one wins, so `.gg/config` overrides `~/.ggconfig`):

    parallel.jobs=10
    filter.tags=frontend,docs

Examples:

    # Forcibly sync just one project at a time
    GG_PARALLEL_JOBS=1 gg sync

    # Sync several projects at once
    GG_PARALLEL_JOBS=10 gg sync


`GG_CORE_REPO`
--------------

* Environment: `GG_CORE_REPO`
* Default: `https://github.com/fidian/gg-core.git`

Used by `gg init` to clone gg-core.  Point it at your own fork or a local copy.  Groups that are already initialized keep using the remote of their `.gg/gg-core` repository.
