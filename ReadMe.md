# Rusty Ferrite: docs

The documentation of [Rusty Ferrite](https://github.com/RustyFerrite): an unofficial, open-source game in Rust. It is
**not Minecraft** and contains no Minecraft files ([details](docs/legal.md)).

The pages are Markdown files in `docs/`; [MkDocs](https://www.mkdocs.org) with the Material theme turns them into a
site that GitHub Pages serves at <https://rustyferrite.github.io/docs/>.

## Write

- One topic per file. Add a page to `nav` in `mkdocs.yml`.
- Pages in `game/`, `launcher/`, `buildtools/` and `modding/` match the repositories of the same name.
- No Minecraft assets in pages or images, ever.

## Preview locally

```sh
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt     # Windows; on Linux/macOS: .venv/bin/pip
.venv\Scripts\mkdocs serve                        # http://127.0.0.1:8000, reloads on every save
.venv\Scripts\mkdocs build --strict               # fails on a broken link
```

## Publish

Every push to `main` runs `.github/workflows/pages.yml`, which builds the site with `--strict` and deploys it to GitHub
Pages. One-time setting in the repository: Settings → Pages → Source: **GitHub Actions**.
