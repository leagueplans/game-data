# Game data for leagueplans

The Old School RuneScape data behind [leagueplans](https://www.leagueplans.com), kept apart from [the app](https://github.com/leagueplans/leagueplans.github.io) so that it can be updated on its own. The app is built from the latest commit on `main` here. So far, it holds the game's items.

## Files

- `items/items.json`: the items, with a line for each, so that an update can be read as a diff.
- `items/icons/<item ID>/`: an item's icons. Most items have one. Those drawn differently in larger stacks, such as coins, have one for each, named by the smallest quantity that it's for.

`items.json` has three parts:

- **`nextID`**: the ID that the next new item will get. It only ever goes up.
- **`items`**: each entry is the item's page on the [OSRS wiki](https://oldschool.runescape.wiki), its ID, and its data. The page is given by its wiki page ID and, as a page can describe several items, which version of the item it is.
- **`retired`**: what became of items that are no longer in the game. Each entry is an ID, and either the item it was merged into or, if nothing took its place, its last data.

## Item IDs

The IDs are our own, rather than the game's or the wiki's, which both change from time to time. Players' plans are saved in their browsers and refer to items by these IDs, so an ID must never pass to a different item, even once its own has left the game.

## Changing the data

Every Friday, [a workflow](.github/workflows/update-items.yml) scrapes the items from the wiki and opens a pull request with what changed. Merging it publishes the site with the new data. The tools it uses are in the app's repository, and check that no ID changes meaning.

The workflow leaves anything that takes a person to decide, such as what became of an item that's left the wiki, and attaches it to its run as `items-to-review`. If there's nothing else to update, it opens an issue instead of a pull request. To settle what's left, unzip `items-to-review` into `tmp/dump` here, run `npm run scrapereviewer` in the app's repository, with `sbt ~scrapereviewer/fastLinkJS` alongside it, and pick this checkout. To scrape the items yourself, see [the app's README](https://github.com/leagueplans/leagueplans.github.io/blob/main/ui/README.md#item-data).

Avoid editing `items.json` by hand: if something's wrong, correct it on the wiki, and the next update will pick it up.

## Attribution

The data comes from the [Old School RuneScape Wiki](https://oldschool.runescape.wiki), whose text is available under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). That licence doesn't cover the icons, which are Jagex's.

Created using intellectual property belonging to Jagex Limited under the terms of Jagex's [Fan Content Policy](https://legal.jagex.com/docs/policies/fan-content-policy). This content is not endorsed by or affiliated with Jagex.
