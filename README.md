# UCUCraft wiki

The wiki of the UCUCraft Minecraft server, at **https://ucucraft.github.io**.

It has placeholder pages for how the server works (**Mechanics**: the world, seasons and weather, farming, countries, skills, ships and more), each a short accurate summary waiting for a full guide. It also holds every custom 3D model on the server, each one turnable and animated in the browser:

- **Creatures**: every mob, animal and mount, with its moves, habitat and abilities.
- **Ships**: the pirate fleet under sail with crews on deck, and the block builds you get when you capture a ship.
- **Items**: season and weather items, crops at every growth stage, seeds, harvests and dishes, with what each one does, where it drops and what it is made from.

## How it is built

The site is built with [Zensical](https://zensical.org). This repo holds its design and the hand-written pages: `zensical.toml` (theme, colours, menu) and `docs/` (home page, about page, `stylesheets/extra.css`). Nothing generated is committed here. The [Wiki workflow](.github/workflows/wiki.yml) checks out the source repos and runs [`art/wiki.py`](https://github.com/ucucraft/ucucraft-mobs/blob/main/art/wiki.py) from ucucraft-mobs, which adds a page for every model to a copy of `docs/`. Then it runs `zensical build` and deploys the result to GitHub Pages:

| Source | What it gives the wiki |
|---|---|
| [ucucraft-mobs](https://github.com/ucucraft/ucucraft-mobs) | every model (`art/`), the 3D viewer (`art/wiki/`) and which mobs drop which items |
| [ucucraft-items](https://github.com/ucucraft/ucucraft-items) | item names, lore, food values and recipes |
| [ucucraft-weather](https://github.com/ucucraft/ucucraft-weather) | how clothing, tools and food warm or cool you, and weather finds |
| [ucucraft-farming](https://github.com/ucucraft/ucucraft-farming) | where each crop grows and how |

It runs on every push here, on demand, and hourly. The hourly run compares the sources' latest commits with `build.json` on the live site and rebuilds only when one has moved. To publish a change at once:

```sh
gh workflow run wiki.yml -R ucucraft/ucucraft.github.io
```

To preview locally, from a checkout of ucucraft-mobs next to this repo and the other sources:

```sh
pip install -r art/requirements.txt          # numpy, pillow, pyyaml, zensical
python art/wiki.py --site ../ucucraft.github.io --out /tmp/wiki
cd /tmp/wiki && python -m zensical serve      # http://localhost:8000
```

To add a hand-written page, put a Markdown file in `docs/` and list it in `nav` in `zensical.toml`. Keep the `  # models` line there: the generated Creatures, Ships and Items menus go in its place.
