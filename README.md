# Game data for leagueplans

The Old School RuneScape data behind [leagueplans](https://www.leagueplans.com), kept apart from [the app](https://github.com/leagueplans/leagueplans.github.io) so that it can be updated on its own. The app is built from the latest commit on `main` here. So far, it holds the game's items and shops, and the places on the wiki's maps.

## Files

- `items/items.json`: the items, with a line for each, so that an update can be read as a diff.
- `items/icons/<item ID>/`: an item's icons. Most items have one. Those drawn differently in larger stacks, such as coins, have one for each, named by the smallest quantity that it's for.
- `shops/shops.json`: the shops, with a line for each.
- `shops/overrides.json`: corrections to what the wiki says about shops, written by hand. The app doesn't use it, but the scraper does.
- `shops/findings.json`: what the last scrape of the shops said that a person should look at, such as things for sale that aren't one of our items. The app doesn't use it.
- `places/places.json`: places from the wiki's location, activity, and shop pages, with a line for each. The app's map search uses them to fill the gaps in the game's own place names, which are in [map-tiles](https://github.com/leagueplans/map-tiles).

`items.json` has three parts:

- **`nextID`**: the ID that the next new item will get. It only ever goes up.
- **`items`**: each entry is the item's page on the [OSRS wiki](https://oldschool.runescape.wiki), its ID, and its data. The page is given by its wiki page ID and, as a page can describe several items, which version of the item it is.
- **`retired`**: what became of items that are no longer in the game. Each entry is an ID, and either the item it was merged into or, if nothing took its place, its last data.

`shops.json` has the same three parts:

- **`nextID`**: the ID that the next new shop will get. It only ever goes up.
- **`shops`**: each entry is one stock table on a shop's wiki page, with an ID, where the shop is, and what it sells. A page with several tables is several shops, told apart by a label. Items are given by their IDs in `items.json`, and markups and rises in tenths of a percent of the item's value, so a markup of 1,000 is 100%.
- **`retired`**: the IDs of shops that have gone, each with the ID of the one that replaced it, or `null` if none did.

`overrides.json` has two parts. Whatever it says replaces what was scraped, and each entry says why it's needed, in `why`:

- **`regions`**: the region that a place is in, for every shop there. `place` is the whole of the place's name on the wiki.
- **`shops`**: each entry is for the shop's wiki page that `page` names, or for one of its stock tables, if `table` gives that table's label. It can have either or both of:
  - **`kinds`**: the kinds of shop that it's listed under. An empty list is for none.
  - **`items`**: what's really sold in place of something that the wiki lists, at the same price and with the same stock. An empty list leaves it out. This is always for the whole page, so it can't be used with `table`.

Each entry in `places.json` is a name, a point in the game's coordinates, and `kind`, which is how large the map writes the name: `Local`, `Town`, or `Kingdom`. Several entries can share a name. Places have no IDs, as saved plans don't refer to them.

## IDs

Items' and shops' IDs are our own, rather than the game's or the wiki's, which both change from time to time. Players' plans are saved in their browsers and refer to items and shops by these IDs, so an ID must never pass to a different one, even once its own has left the game.

## Changing the data

Every Friday, [a workflow](.github/workflows/update-game-data.yml) scrapes the items, shops, and places from the wiki and opens a pull request with what changed. Merging it publishes the site with the new data. The tools it uses are in the app's repository, and check that no ID changes meaning.

The workflow leaves anything that takes a person to decide, such as what became of an item that's left the wiki, and attaches it to its run as `items-to-review`. If there's nothing else to update, it opens an issue instead of a pull request. To settle what's left, unzip `items-to-review` into `tmp/dump` here, run `npm run scrapereviewer` in the app's repository, with `sbt ~scrapereviewer/fastLinkJS` alongside it, and pick this checkout. If it's a shop that needs a person, the report says what to change in `shops.json`, and there's nothing to unzip. To scrape the items yourself, see [the app's README](https://github.com/leagueplans/leagueplans.github.io/blob/main/ui/README.md#item-data).

Avoid editing the files by hand, unless a report says to: if something's wrong, correct it on the wiki, and the next update will pick it up. If the wiki is right, but what it says doesn't suit the app, add an entry to `shops/overrides.json`, which also takes effect at the next update. `findings.json` lists what each entry replaced, and any that no longer change anything, which can be removed.

## Attribution

The data comes from the [Old School RuneScape Wiki](https://oldschool.runescape.wiki), whose text is available under [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). That licence doesn't cover the icons, which are Jagex's.

Created using intellectual property belonging to Jagex Limited under the terms of Jagex's [Fan Content Policy](https://legal.jagex.com/docs/policies/fan-content-policy). This content is not endorsed by or affiliated with Jagex.
