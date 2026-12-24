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

The data is scraped from the wiki and applied with tools in the app's repository, which check that no ID changes meaning. Avoid editing `items.json` by hand: if something's wrong, correct it on the wiki, and the next update will pick it up.

## Attribution

The data comes from the [Old School RuneScape Wiki](https://oldschool.runescape.wiki), whose text is available under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). That licence doesn't cover the icons, which are Jagex's.

Created using intellectual property belonging to Jagex Limited under the terms of Jagex's [Fan Content Policy](https://legal.jagex.com/docs/policies/fan-content-policy). This content is not endorsed by or affiliated with Jagex.
