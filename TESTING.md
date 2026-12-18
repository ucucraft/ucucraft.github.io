# Testing and known bugs

This file feeds the repo's GitHub issues. Each `###` entry under **Known bugs** becomes a Bug issue, and each one under **To test** a Testing issue. After adding entries, run `python3 scripts/sync_issues.py <path to this checkout>` from [ucucraft/.github](https://github.com/ucucraft/.github). It opens the missing issues and writes their numbers after the headings. When an issue is closed, remove its entry.

## Known bugs

No known bugs.

## To test

### Every model, item and ship page · #1

**Kind:** Needs testing · **Environment:** desktop and phone browsers

- [ ] Every 3D model loads and turns, on Chrome, Firefox and Safari, and on a phone
- [ ] Items and ships pages match the current Items and BlockShips builds
- [ ] The wiki workflow ran after the last model, item or ship change, and the pages show it

### Navigation, search and links · #2

**Kind:** Needs testing

- [ ] Search finds mobs, items and mechanics pages
- [ ] No broken links, including links to the GitHub repos
