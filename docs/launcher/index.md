# Launcher

The launcher is a Tauri 2 program (Rust core, React user interface). It works offline first; Microsoft sign-in is
implemented but not enabled yet.

What it does:

1. **Setup:** finds your own Minecraft: Java Edition copy and Java, then prepares the game's resources **locally**.
2. **Versions:** imports or builds game versions and installs releases and updates.
3. **Instances and profiles:** separate game folders with their own mods; offline profiles with skins.
4. **Mods:** one `mods/` folder per instance; native mods are built into the game on your computer.
5. **Play:** starts the game of the chosen instance.

Every job (preparing, building, playing) writes a log file to `logs/` in the launcher's data folder. When a build
fails, the job panel shows the step that failed and offers "Open log".

The launcher's version is independent of Minecraft's ([Versions](../versioning.md)).
