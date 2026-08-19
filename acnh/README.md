# ACNH crafting page

`acnh-crafting.html` — a single self-contained page that answers one question:
**which recipes turn a given material into the most bells?**

Pick a material, get the top three crafts ranked by net profit.

- No build step, no runtime dependencies, no network calls. Open the file, or
  serve it statically.
- All 899 craftable recipes and 226 materials are embedded in the file.
- Profit = crafted item's sell price − raw sell value of everything consumed.

## Two modes

- **Only this material** — recipes made from that material alone. This is the
  honest "convert my pile into bells" answer.
- **Any materials** — every recipe using it, ranked by net profit per craft.
  The per-unit figure is deliberately hidden here, because when a recipe needs
  other ingredients most of the gain comes from those, not from the material
  you picked.

## Data

Built from the community ACNH spreadsheet, via the `animal-crossing` npm
package (`lib/data/Items.json`, `Creatures.json`, `Recipes.json`).

One trap worth recording: the `Recipes` sheet's own `sell` field is the price
of the **recipe card**, not the crafted item — it reads 200 for 892 of 924
entries. Crafted values have to be joined through `craftedItemInternalId`
against the items data.

The 24 recipes with no resolvable sell price are all non-sellable structural
pieces (pillars, island counters, construction kits) and are omitted.

## Note

This directory is unrelated to the MCP server at the repo root. It is excluded
from the published npm package by the `files` allowlist in `package.json`.
