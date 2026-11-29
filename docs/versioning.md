# Versions

Every repository has a `VERSION` file in its root. It is the single source of the version; Cargo manifests,
`tauri.conf.json` and release names follow it, and `tools/check_version.py` checks that they do.

| Part | Format | Example | Follows Minecraft? |
| --- | --- | --- | --- |
| Game | `<Minecraft version>-<own version>` | `26.3-0.1.0` | yes |
| Build tools | `<Minecraft version>-<own version>` | `26.3-0.1.0` | yes, always the game's Minecraft part |
| Launcher | `<own version>` | `0.1.0` | no, free semantic versioning |

- **The Minecraft part** is the Minecraft: Java Edition version whose world format and data the game reads. It changes
  only when the game moves to a new Minecraft version. The game checks it against `ferrite_core::version::VERSION_ID`.
- **The own part** is [semantic versioning](https://semver.org): patch for fixes, minor for new features that keep
  mods and worlds working, major for breaking changes.
- **Game and build tools move together** on the Minecraft part. A mod built with the tools of `26.3-x` targets the
  game line `26.3-*`.
- **The launcher** is independent: it installs and starts any game version it can read, and updates itself on its
  own line.

## Changing a version

```sh
python tools/check_version.py                  # is everything consistent?
python tools/check_version.py --set 26.3-0.2.0 # write VERSION and every manifest, then check
```

Then commit on `main`, cut the version branch ([Branches and releases](branching.md)) and tag the release.

## Mod compatibility follows this line

A mod states which game it was made for; what that promises is described in [Compatibility](modding/compatibility.md).
