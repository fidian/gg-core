GG Manifest
===========

A manifest repository contains a single file that tells [gg] what projects to clone and where they are stored. It's an INI-style file. Let's dive right in with an example:

    [project-name]
    remote=git@github.com:example/project.git
    path=project-name

    [second-project]
    remote=git@github.com:example/second-project.git
    path=second-place
    branch=develop
    tags=tag1,tag2

    [config]
    remote=git@github.com:example/config.git
    path=data/config
    tags=tag2

If this were a useful file and someone ran `gg sync` in an initialized directory, the folder structure would look like this when done:

    /home/user/initialized-directory/.gg/gg-core    # Most of the gg commands
    /home/user/initialized-directory/.gg/manifest   # Repo with the above file
    /home/user/initialized-directory/project-name   # The first project
    /home/user/initialized-directory/second-place   # The second project, develop branch
    /home/user/initialized-directory/data/config    # The config project


INI Format and Keys
-------------------

The format is an INI file so that additional properties can be associated with each project. Section names are just identifiers and are used for display purposes only. A section named `default` is not a project. It has the values for projects that do not list a setting, such as `branch=main` or `tags=work`. It does not change gg's own repositories, `.gg/gg-core` and `.gg/manifest`, and neither does a section with one of these names.

Comments are supported with either `#` or `;` as the first character on the line.  Spaces around section names, keys and values are removed.  When a key is listed twice in a section, the last value is used (except `tags`, below).  Section names and keys are case sensitive: `[App]` and `[app]` are two projects, and `Path=` is not `path=`.  Settings before the first section are ignored.  Values are used as written: backslashes and a trailing `=` are kept.  When a section is listed twice, its settings are merged into one project.  A section with no settings at all, only `[name]`, is a project without a path; `gg` reports "No path set" for it.

The file is read with the [ini] library (with `--keep-case`).

A manifest is data, never code.  Section names and values are not run by a shell, so anyone may safely write one.  To keep a manifest from changing files outside the group, `gg` refuses (and reports) projects whose settings break the rules below.


### `remote`

This lists the remote URL to use for the initial git clone.  `gg` clones to a temporary folder next to the project's folder, named `.gg-clone.` with random letters, and moves the project to its place when the clone is complete.  If `gg` is killed, the next `gg sync` or `gg pull` removes that folder and clones again.  An empty folder that exists already stays, with its permissions: the temporary folder is inside it, and the files are written into it as the last step.  When that step is interrupted or fails, such as on a full disk, `gg status` says that the clone is not complete, and the next `gg sync` or `gg pull` writes the missing files or tells what to do.  While another `gg` is still writing files there, these commands wait for up to 30 seconds and then write the missing files too.  When something else appears in the project's place while `gg` is cloning, it stays, and the project counts as failed.

Examples:

    [Sample Project]
    remote=https://github.com/example/project.git
    path=project/

The remote must not start with `-`, because git would read it as an option, or with `ext::` or `fd::`.  Git's `ext::` remote helper, which runs commands, is also turned off when `gg` updates a repository or its submodules (this needs git 2.12 or newer).

The address is only used to clone the project.  When you change it, `gg status` shows which checkouts still use another address and how to change them.  It is enough when one of the checkout's remotes has the address, so your own fork can be `origin`.  A `.git` at the end and your own user name make no difference.  Passwords and tokens in addresses are shown as `HIDDEN`, and so is a user name in a web address, because it can be a token.


### `path`

The path is the destination directory where the repository should be checked out.  It is relative to the group folder and must stay inside it.  These paths are refused:

* Absolute paths, such as `/srv/project` or `C:/project`.
* Paths with a `..` part, such as `../project` or `a/../../b`.
* Paths with a `.git` or `.gg` part in any upper or lower case, such as `project/.git/hooks` or `./.GG/x`.  The `.gg/` folder belongs to `gg`.
* Paths that go through a symbolic link that already exists, such as `link/project` when `link` is a symbolic link.  It could point anywhere.
* Paths that start with `-`, or contain a backslash, a colon or a control character.
* Paths with a part that Windows reads as another name: only dots and spaces, such as `...`, and short names such as `git~1`.

A project may be inside the folder of another project, in any order in the manifest: the outer one is always cloned and updated first.  When the filter for tags leaves the outer one out and it is not there yet, the inner one is not cloned.  A project without a `remote` only names a folder, so projects inside it do not wait for it.  Two projects can not have the same path; `gg` refuses both, unless the filter leaves one of them out.

Git sees the inner project as a new folder in the outer one, so `gg status` shows the outer one as dirty.  To hide it, add the folder to `.git/info/exclude` in the outer project, such as `/plugins/mine/`, or to its `.gitignore` for everyone.

If the folder exists and is empty, the project is cloned into it and the folder keeps its permissions.  If it has files and is not a git repository, `gg` leaves it alone and counts it as failed.

Examples:

    [Apache Configs]
    ; Installs this repository to config/apache/
    remote=https://github.com/example/apache-config.git
    path=config/apache/


### `branch`

This setting is optional. When specified, this affects the branch that is initially cloned. Also, when the current branch of the repository doesn't match the branch listed in the manifest, `gg status` will report it.

When not specified, the default branch is cloned from the repository. Also, `gg status` will never report that a repository is off the normal branch.

`gg checkout` with no branch switches each repository to this branch.  A branch that starts with `-` is refused.


### `tags`

This setting is optional. If used alongside filtering (see the [config settings] for `filter.tags`), it marks the repository with certain labels, which can limit what repositories are acted upon by commands such as `gg sync`.

Tags can be listed in two ways, and both can be used in the same project.  A `tags=` line lists several tags separated by commas (or spaces).  The key may also be repeated, as `tags=` or `tag=`, to put one tag (or a list) per line.  A project's tags are all of them together; a tag that is listed more than once counts once.  Tags are case sensitive.

    [comma-list]
    tags=tag1,tag2

    [one-per-line]
    tag=tag1
    tag=tag2

    [both]
    tags=tag1,tag2
    tag=tag3

A project with no tags uses the tags of the `default` section, if it has any.


[config settings]: config.md
[ini]: https://github.com/bpm-rocks/ini
[gg]: https://github.com/fidian/gg
