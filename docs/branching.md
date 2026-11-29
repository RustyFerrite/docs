# Branches and releases

The same rules apply to the game, launcher and build-tools repositories (they are repeated in each `AGENTS.md`).

## Branches

| Branch | Name | Lives | Purpose |
| --- | --- | --- | --- |
| Main | `main` | forever | Always current, always builds. New work lands here. |
| Version | exactly the version, e.g. `26.3-0.1.0` (launcher: `0.1.0`) | forever | The state of one released version, for fixes to that version. A new version gets a **new** branch, cut from `main`. |
| Feature | `feature/<short-name>` | until merged | A larger feature that takes several commits. Cut from `main` (or from the version branch it fixes). **Deleted once merged.** |

- Small tasks go straight to `main`; one commit per plan task, message `G1.3: <what>`.
- A fix for an old version is made on its version branch and then merged forward into `main`.
- Never push to a remote that is not the project's; nothing is pushed without the owner's go-ahead.

## Releasing a version

1. `python tools/check_version.py --set <version>` on `main`, commit.
2. Cut the version branch from that commit: `git branch <version>`.
3. Tag it `v<version>` and build the release package from the repository (never from a prepared folder).
4. Publish the package with its `ferrite-release.json` checksums and signature. The release text starts with the
   [Not Minecraft](legal.md) notice.
5. Players receive it through the launcher's update function.

## Documentation

This repository is the project's documentation. A change that alters what players or mod authors see updates its page
here in the same piece of work. Pushing to `main` publishes the site (see the README).
