# Not Minecraft

Rusty Ferrite is an independent, unofficial project. This page is the one place every README, release text and the
launcher refer to. It is a statement of how the project works, not legal advice.

## What this project is not

- It is **not Minecraft** and not a Minecraft product. It is not approved by, associated with or endorsed by Mojang AB
  or Microsoft.
- "Minecraft" is a trademark of Mojang AB. It is used here only to say which game's world format and data Rusty Ferrite
  can read ("compatible with Minecraft: Java Edition 26.3"). It is never part of the project's own name, logo or
  package names.

## What is published, and what is not

| Published in the RustyFerrite repositories and releases | Never published |
| --- | --- |
| Rusty Ferrite's own source code (game, launcher, build tools) | Minecraft's code or decompiled source |
| Its own documentation and its own assets (fonts, UI, icons) | Minecraft's textures, sounds, models, language files, jars |
| Mods' source that their authors choose to share | The prepared resources folder (`.local/`, the launcher's `resources/`) |
| Checksums and signatures of its own releases | Screenshots or fixtures that contain Minecraft's assets |

The game repository enforces this with a check (`tools/check_public_tree.py`, installed as a git hook with
`git config core.hooksPath .githooks`) that rejects files that look like Minecraft's. Release packages are built from
the repository, never from a prepared folder. The same check is to run in CI once the repositories have workflows.

## How it works for players

1. You install your own, legally obtained copy of Minecraft: Java Edition 26.3.
2. The launcher finds it and **prepares the game's resources locally** on your computer from your copy.
3. Rusty Ferrite plays from that prepared folder. It never leaves your computer; do not share it.

## Rules for contributors and mod authors

- Do not commit, attach to an issue, or put into a release anything taken from a Minecraft installation.
- Do not name a mod, a pack or a release in a way that suggests it is Minecraft or made by Mojang or Microsoft.
- Mods should ship their own assets or reference the player's prepared resources; they must not bundle Minecraft's.
- If you find a file in a repository that looks like it came from Minecraft, report it as a security issue so that it
  is removed from the history, not only from the latest commit.
