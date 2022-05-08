## Prerequisites

This wiki page uses [GnuPG (GPG)](https://gnupg.org) as the designated tool for creating PGP signatures.
On Arch Linux this is easily installable with `pacman -S gnupg`.

## Using a Safe Environment

GnuPG allows users to define which directory to use for the keyring with the `GNUPGHOME` environment variable.
We recommend that you use a separate keyring directory to avoid messing with any keys in your default keyring.

> This isn't strictly required to create and use keys, but it can help with key identification and separation of concerns.

To do this, first create a directory with the correct permissions:

`mkdir ~/.blinky-keyring && chmod 700 ~/.blinky-keyring`

Then export the environment variable for your current session:

`export GNUPGHOME=~/.blinky-keyring`

Note that if you restart your terminal, this setting will be discarded and you will have to re-export the env var.

You can also prepend `GNUPGHOME=<dir>` to any GPG command to set the variable for a single command (ex. `GNUPGHOME=~/.blinky-keyring gpg --list-keys`).

## Creating a Signing Key

Creating a key is as simple as `gpg --full-generate-key`.

GPG will ask some questions to setup the key.

The key should be `RSA and RSA` with a `4096` bit-long key size.

The expiration is a personal decision.
It is recommended to use case with expirations, but you must decide how long that expiration should be according to your needs.

GPG also asks for a Name, Email, and Comment.
These can be whatever you like.

The last thing GPG asks for is a password.
Blinky does not currently support password protected keys, so you must skip the prompt and ensure there is no password (or a blank password) on the key.

## Exporting the Key

To export a key, we first need the Key ID.
We can get it by using `gpg --list-secret-keys` to show all of the keys in the keyring.
The ID is the long string of random hexadecimal characters shown above the name and comment.

__Example:__

```text
-----------------------------------------
sec   rsa4096 2022-05-08 [SC] [expires: 2026-05-07]
      84F69420E943562187362224EA9B9B90CF691021   <------- Key ID
uid           [ultimate] My Name (Blinky Database Signing Key) <email@example.com>
ssb   rsa4096 2022-05-08 [E] [expires: 2026-05-07]
```

Once we have the key we can use `gpg --export-secret-keys <Key ID> > blinky-sign-db.key` to save the key data into a file named `blinky-sign-db.key`.
This filename doesn't matter.

__Example:__ `gpg --export-secret-keys 84F69420E943562187362224EA9B9B90CF691021 > blinky-sign-db.key`

## Using the Key with Blinky

The `BLINKY_SIGNING_KEY` env var points Blinky to the key file to use for signing the package database.
This can also be accomplished with the `--signing-key` CLI flag or the `SigningKey` field in the config file. <!-- TODO: Link "config file" to the config Wiki page -->

### Docker

The container image is already setup to use `/sign-db.key` in the container as the signing key.
To use your key file in Docker, you simply need to mount the file to `/sign-db.key`.
This is achieved using `--volume <path>:/sign-db.key` in the Docker CLI or

```yaml
...
    volumes:
      - <filepath>:/sign-db.key
...
```

in a `docker-compose.yaml` file.

## Importing the Key on Client Machines
