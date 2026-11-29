# Game

The game is written in Rust (wgpu) and plays worlds in the format of Minecraft: Java Edition 26.3. It is an independent
continuation of the open-source Horizon project and reads its resources from a prepared copy of **your own**
Minecraft installation. It is [not Minecraft](../legal.md).

- Source: `RustyFerrite/game`. Versions: `<Minecraft version>-<own version>` ([Versions](../versioning.md)).
- Players normally start it through the [launcher](../launcher/index.md).
- The repository's own `docs/` folder holds the technical reference inherited from Horizon (architecture, parity
  harnesses, hosting, mods). Pages that players or mod authors need are moved into this site step by step.

!!! note "Status"
    Not every page of the inherited reference has been updated for the new name yet; where it says "Horizon" or
    `horizon-*`, read `ferrite-*`.
