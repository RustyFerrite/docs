# Compatibility

The goal: **a mod should keep working across as many game versions as possible.** How far that reaches depends on the
mod's kind. This page separates what holds today from what is planned.

## Today

| Kind | Bound to | What the tools enforce |
| --- | --- | --- |
| Content | the data formats of the game line | nothing yet beyond the manifest's `game` field |
| Trait | the **hook API version** (`hooks` in `horizon-native.json`) | a mod that needs a higher hook version than the game has is left out, with the reason shown |
| Mixin | the **exact game revision** it was written against | the mixin tool refuses a mod built for another revision (`E_REVISION`); it must be rebuilt for each game version |

A mod that is left out never stops the others: the build continues and the log names the mod and the reason.

## Advice for mod authors

1. Prefer **content** where data is enough.
2. Prefer **trait** mods over mixins: they only need the hook API, which is designed to grow without breaking.
3. Use **mixins** only for what no hook offers, and expect to rebuild them for each game version. Ask for a hook
   instead; a hook added once makes every trait mod independent of the game's internals.

## Planned

- A stable, versioned hook API: hooks are only added, never changed; a breaking change bumps a major hook version.
- A mod declares a **range** of game versions (`26.3-0.1` to `26.3-0.x`) instead of one revision; trait and content
  mods are accepted inside the range.
- Mixin mods carry a revision **range** and a check that the patched functions still look the same.
- A compatibility report per mod in the launcher: works, rebuilt, left out (and why).
