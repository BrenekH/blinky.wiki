### Prerequisites

This wiki page uses [GnuPG (GPG)](https://gnupg.org) as the designated tool for creating PGP signatures.
On Arch Linux this is easily installable with `pacman -S gnupg`.

### Using a Safe Environment

GnuPG allows users to define which directory to use for the keyring with the `GNUPGHOME` environment variable.
We recommend that you use a separate keyring directory to avoid messing with any keys in your default keyring.

To do this, first create a directory:

`mkdir ~/.blinky-keyring`

Then export the environment variable for your current session:

`export GNUPGHOME=~/.blinky-keyring`

Note that if you restart your terminal, this setting will be discarded and you will have to re-export the env var.

You can also prepend `GNUPGHOME=~/.blinky-keyring` to any GPG command to set the variable for a single command (ex. `GNUPGHOME=~/.blinky-keyring gpg --list-keys`).
