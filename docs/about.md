# About this wiki

This wiki is built from the server's own sources, so it shows exactly what the plugins use.

| Source | What it gives the wiki |
|---|---|
| [ucucraft-mobs](https://github.com/ucucraft/ucucraft-mobs) | Every model (drawn in `art/`), creature facts and which mobs drop which items |
| [ucucraft-items](https://github.com/ucucraft/ucucraft-items) | Item names, descriptions, food values and recipes |
| [ucucraft-weather](https://github.com/ucucraft/ucucraft-weather) | How clothing, tools and food warm or cool you, and weather finds |
| [ucucraft-farming](https://github.com/ucucraft/ucucraft-farming) | Where each crop grows and how |

The [wiki workflow](https://github.com/ucucraft/ucucraft.github.io/blob/main/.github/workflows/wiki.yml) rebuilds the site whenever one of these repos changes. It checks every hour and can also be run by hand. The commits each build came from are listed in [build.json](build.json).

## Writing pages

Pages that are not generated from the models are Markdown files in [`docs/`](https://github.com/ucucraft/ucucraft.github.io/tree/main/docs) of the wiki repo, like this one. Add a file there and list it in `nav` in `zensical.toml`. The site is built with [Zensical](https://zensical.org), so its Markdown features (admonitions, tables, tabs, grids) are available.

## Working on the server

The code for every plugin is in the [UCUCraft organization](https://github.com/ucucraft) on GitHub. The [navigation page](https://github.com/ucucraft/.github/blob/main/NAVIGATION.md) says which repo owns which part of the game and lists every document across them.
