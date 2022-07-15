## Creating a repository

The Blinky server will automatically setup the file system for any paths in the `BLINKY_REPO_PATH` environment variable (or the `--repo-path` cli argument).
The format of `RepoPath` is the same as that of the Linux `PATH` environment variable, each path is separated with a colon (:).
For example, `/storage/repo1:/storage/repo2:/storage/repo3`.
The repository name will be the last segment of the path (ex. `/storage/my_binary_repo` -> `my_binary_repo`).

Currently, in order to generate the repository database, a package needs to be uploaded with `blinky upload`.
This is considered a bug and is being tracked in [Issue #16](https://github.com/BrenekH/blinky/issues/16).

## Accessing a repository

<!-- TODO: Write about accessing the repository from pacman -->

## Managing packages

The easiest way to manage packages on a Blinky server is with the Blinky CLI.

### Logging in

After installation, the first item of business is to login to the server.
This is done by using the `blinky login` sub-command, like so: `blinky login http://<server_url>:<server_port>`.

Adding the `--default` flag (`blinky login --default <url>`) will set the server that is being logged into as the default server to use for the other management sub-commands.
Any server that is not the default will require the use of the `--server` flag.

### Uploading a package

To upload a package to a repository, use `blinky upload <repo_name> <package file 1> <package file 2>`.
Any number of packages can uploaded at once by simply specifying each file.

If a file that matches the package's name with `.sig` appended at the end exists, it will be uploaded as well as a signature file for that package.

### Removing a package

To remove a package from a repository, use `blinky remove <repo_name> <package name 1> <package name 2>`.
Any number of packages can be removed at once by specifying each package name.

## Common Configuration Options

<!-- TODO: Write about config options that a starting user may want to know about -->
