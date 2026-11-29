# Modding

All mods of an instance live in one folder, `mods/`, and are switched on and off in `mods.txt`. A mod is a `.hmod`
file (or a development folder) and can be one of three kinds:

| Kind | What it is | Build |
| --- | --- | --- |
| Content | blocks, items, recipes and assets from data | nothing to compile |
| Trait | native code: a crate implementing the game's `Hooks` trait | linked into the game; the game's source is not changed |
| Mixin | native code that patches the game's source | the game is patched and built (first build takes minutes) |

One file can hold content and native code together.

Create a mod with the [build tools](../buildtools/index.md); see [Compatibility](compatibility.md) to choose the kind
that keeps working across game versions.
