# Build tools

`ferrite-mod` creates, checks, packs and builds mods; the library `ferrite-build` does the building and is also used
by the launcher.

```text
ferrite-mod new <folder> --kind content|trait|mixin
ferrite-mod check <folder>
ferrite-mod pack <folder>
ferrite-mod build <mod>
ferrite-mod warm        # prepare the build cache once; afterwards the first mod builds in seconds
```

Native mods are compiled **on your computer** against the game's source, with a Rust toolchain that the tools can
download for you (a portable one) if you have none. The first build takes minutes, later builds seconds.

Versions follow the game ([Versions](../versioning.md)): the build tools of `26.3-x` build mods for the `26.3-*` game.
