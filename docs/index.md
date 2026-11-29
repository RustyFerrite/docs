# Rusty Ferrite

Rusty Ferrite is an open-source game written in Rust. It plays worlds in the format of Minecraft: Java Edition and
loads its resources from a copy of that game that you own. It consists of three parts:

| Part | What it does |
| --- | --- |
| [Game](game/index.md) | The game itself: renderer, world, mobs, redstone, multiplayer. |
| [Launcher](launcher/index.md) | Finds your own copy, prepares the resources locally, manages instances, profiles and mods, builds mods into the game and starts it. |
| [Build tools](buildtools/index.md) | Create, check, pack and build mods. The launcher uses the same library. |

!!! warning "Not Minecraft"
    Rusty Ferrite is an independent, unofficial project. It is **not Minecraft** and is not approved by, associated
    with or endorsed by Mojang AB or Microsoft. It contains no Minecraft code or assets; everything derived from your
    copy is prepared and built locally on your computer. Read [Not Minecraft](legal.md).

## Where to start

- **Players:** install the launcher, point it at your own Minecraft: Java Edition copy, let it prepare the game.
- **Mod authors:** [Modding](modding/index.md) and [compatibility](modding/compatibility.md).
- **Contributors:** [Versions](versioning.md) and [branches and releases](branching.md).

## Source

All repositories live in the GitHub organisation [RustyFerrite](https://github.com/RustyFerrite): `game`, `launcher`,
`build-tools` and this `docs` repository.
