### Prerequisites

This wiki page uses [GnuPG (GPG)](https://gnupg.org) as the designated tool for creating PGP signatures.
On Arch Linux this is easily installable with `pacman -S gnupg`.

### Using a Safe Environment

GnuPG allows users to define which directory to use for the keyring with the `GNUPGHOME` environment variable.
We recommend that you use a separate keyring directory to avoid messing with any keys in your default keyring.

> This isn't strictly required to create and use keys, but it can help with key identification and separation of concerns.

To do this, first create a directory with the correct permissions:

`mkdir ~/.blinky-keyring && chmod 700 ~/.blinky-keyring`

Then export the environment variable for your current session:

`export GNUPGHOME=~/.blinky-keyring`

Note that if you restart your terminal, this setting will be discarded and you will have to re-export the env var.

You can also prepend `GNUPGHOME=<dir>` to any GPG command to set the variable for a single command (ex. `GNUPGHOME=~/.blinky-keyring gpg --list-keys`).

### Creating a Signing Key

Creating a key is as simple as `gpg --full-generate-key`.

GPG will ask some questions to setup the key.

The key should be `RSA and RSA` with a `4096` bit-long key size.

The expiration is a personal decision, it is recommended to rotate keys every so often, but you don't want it to be so often that maintaining clients becomes an issue.

GPG also asks for a Name, Email, and Comment.
These can be whatever you like.

The last thing GPG asks for is a password.
Blinky does not currently support password protected keys, so you must skip the prompt and ensure there is no password (or a blank password) on the key.

### Exporting the Key

### Using the Key with Blinky

### Importing the Key on Client Machines
