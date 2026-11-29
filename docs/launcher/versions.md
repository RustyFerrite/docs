# Instances and game versions

The launcher's library works like a launcher you may know: every **instance** is its own game folder (saves, mods,
settings) that runs one **game version**. You create as many as you like and pick the version per instance.

## Add an instance

1. **Instances → + Add instance.**
2. Give it a name and a colour.
3. Pick the game version from the list:
    - **Installed**: versions already on your computer (a *Release* you installed before, or a build you made
      yourself).
    - **Online**: releases of the game repository that are not installed yet. They are downloaded when you create
      the instance; the job panel shows the progress.
4. **Create.** The instance appears as a tile; hover it for the play button.

Switch a version later in the instance's overview. Installed versions are shared: ten instances on `26.3-0.1.0` use
one copy of the game.

## Where the releases come from

Releases are the GitHub releases of the `game` repository (`RustyFerrite/game` by default; change it in
**Settings → Game versions from GitHub**). A release is installable when it carries three files:

| File | What it is |
| --- | --- |
| `ferrite-<version>-windows-x64.zip` | The game package: `ferrite-client`, the preparer and a checksum list. No Minecraft files. |
| `SHA256SUMS` | The SHA-256 of the package. |
| `SHA256SUMS.sig` | A signature over that list. |

Before anything is installed the launcher checks the signature against the public keys built into it and the
package against its checksum. GitHub is only the transport: a download that was changed on the way is refused.

!!! note "Private repositories"
    While the repository is private, the launcher needs a read-only token to see its releases. Create a fine-grained
    token with *Contents: read* for that repository and paste it into **Settings → Game versions from GitHub**.
    It is kept in the Windows credential manager, never in a file, a log or the window. A public repository needs no
    token.

## Making a release (maintainers)

```sh
python tools/check_version.py                      # VERSION, Cargo and the Minecraft part agree
cargo build --release -p ferrite-client -p ferrite-prepare -p ferrite-release-sign
python tools/make_release.py --no-build --tag v26.3-0.1.0 --sign-key-file ~/.ferrite/release-signing.key
gh release create v26.3-0.1.0 --repo RustyFerrite/game --target 26.3-0.1.0 \
  dist/release-v26.3-0.1.0/v26.3-0.1.0/*
```

The tag is `v` plus the `VERSION`, the target is the version branch ([Branches and releases](../branching.md)). The
release text starts with the [Not Minecraft](../legal.md) notice. The private signing key stays with the release
manager; only its public half is in the repository (`release-keys.txt`).
