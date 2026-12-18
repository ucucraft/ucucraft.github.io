# UCUCraft wiki agent guide

GitHub Pages site of the `ucucraft` org, built by `.github/workflows/wiki.yml`. The generator and every model live in ucucraft-mobs (`art/wiki.py`, `art/guide.html`), so change pages there. This repo holds the workflow, this guide, the README and any hand-written pages under `pages/`.

Keep the wiki in step with the models: after any model, item or ship change is pushed to its repo, run `gh workflow run wiki.yml -R ucucraft/ucucraft.github.io` and confirm the run passes with `gh run watch`. The hourly run would catch it anyway.

[Plugin conventions](https://github.com/ucucraft/ucucraft-map/blob/main/CONVENTIONS.md) · [Workspace map](https://github.com/ucucraft/ucucraft-map/blob/main/WORKSPACE_MAP.md)
