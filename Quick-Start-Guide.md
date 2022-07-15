## Creating a repository

The Blinky server will automatically setup the file system for any paths in the `BLINKY_REPO_PATH` environment variable (or the `--repo-path` cli argument).
The format of `RepoPath` is the same as that of the Linux `PATH` environment variable, each path is separated with a colon (:).
For example, `/storage/repo1:/storage/repo2:/storage/repo3`.

Currently, in order to generate the repository database, a package needs to be uploaded with `blinky upload`.
This is considered a bug and is being tracked in [Issue #16](https://github.com/BrenekH/blinky/issues/16).

## Accessing a repository

<!-- TODO: Write about accessing the repository from pacman -->

## Managing packages

<!-- TODO: Write about uploading and deleting packages -->

## Common Configuration Options

<!-- TODO: Write about config options that a starting user may want to know about -->
