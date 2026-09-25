# Profit Calculator

Find out which crops, trees and artisan goods earn you the most. Pick a day, season and a few options, press
**Calculate**, and get a sortable table of everything you can still grow, with a full breakdown for each entry.

[Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/19931) · [Changelog](#changelog)

## Install

1. Install [SMAPI](https://smapi.io) and [UI Framework](UI-Framework) (required: the calculator's screens are built
   with it).
2. Optional: [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098) to change settings in game,
   and Custom Bush (by furyx639) if you use modded bushes.
3. Drop the mod into `Stardew Valley/Mods` and start the game.

## Using it

1. Press **F8** (changeable) to open the calculator.
2. Set the options:

   | Option | What it does |
   |--------|--------------|
   | Day, Season | When you would plant. Only crops that can still be harvested are listed. |
   | Produce type | Sell raw, look at **Fruit trees** / **Wild trees**, or pick a machine (Keg, Preserves Jar, Dehydrator, Oil Maker, modded machines...). |
   | Years | For trees and machines: how many years to count (1–10). |
   | Fertilizer type | Speeds growth and / or raises quality. |
   | Pay for seeds / fertilizer | Subtract their cost from the profit. |
   | Max money | With **Pay for seeds** on, hides crops whose seeds cost more than this. |
   | Base stats | Ignore your professions and farming level. |
   | Cross season | Let crops keep producing into the next season(s). Off by default. |

3. Press **Calculate** (or Enter). Results are sorted by **profit per day**; click a column header to sort by it.
4. **Hover a row** for the full breakdown: seed and fertilizer costs, growth and regrowth time, number of harvests,
   drop counts, quality chances, and what the crop is sold as.

Press **Escape** to go back. You can drag, collapse and resize the windows; their position is remembered per save.
In split-screen, each player has their own settings and results.

### Machines

With a machine selected, crops it doesn't accept are hidden. If a recipe takes several items (5 fruit in a
Dehydrator), each crop is worth the product's price divided by that count. The Artisan profession applies, and quality
is ignored because machines don't keep it. Keg goods that age well also get a "machine + Cask" entry.

> **Note:** machines are treated as unlimited. Processing time is shown in the tooltip but doesn't slow anything
> down.

### Trees

Trees pay off over years, so they have their own produce types:

- **Fruit trees**: 28 days to mature in any season, then a fruit a day in season (every day in the greenhouse).
  Quality improves each year after maturity; the tooltip shows the mix.
- **Wild trees** with a tapper: the **Heavy tapper** and **Tree fertilizer** options appear. Growth time is an
  average (wild trees grow by chance), and the Tapper profession bonus applies to syrups.

The tooltip tells you the day a tree pays back its sapling, or that it never does within the window.

## Settings

Change them in Generic Mod Config Menu, or in `Mods/ProfitCalculator/config.json`:

| Setting | Default | Meaning |
|---------|---------|---------|
| `HotKey` | `F8` | Opens the calculator. |
| `ToolTipDelay` | `30` | How long to hover before the tooltip shows, in frames (60 = 1 second). |

The look of the windows (theme, text size) comes from [UI Framework's settings](UI-Framework#configuration) and applies
to every mod that uses it.

## Known limits

- Machines are unlimited (see above).
- Wild tree growth time is an average, so a real tree can mature earlier or later.
- A Mossy Seed is counted as if it always grows into the one mossy tree that produces with a tapper, so its value is
  overstated.

## For mod authors

### Seed prices

Seed prices come from shop stock. Override one by adding the unqualified seed id and a price to the asset
`Mods/6135.ProfitCalculator/SeedPrices` (default content: `assets/SeedPrices.json`):

```json
{
  "Action": "EditData",
  "Target": "Mods/6135.ProfitCalculator/SeedPrices",
  "Entries": { "475": 50 }
}
```

### Manual crops

Crops the game data doesn't describe go in `Mods/6135.ProfitCalculator/ManualCrops`, keyed by seed id (`"472"` or
`"(O)472"`). Manual entries win over built-in data:

```json
{
  "472": {
    "Name": "Parsnip",                  // optional, defaults to the harvest item's name
    "HarvestID": 24,                    // item that drops
    "GrowthTime": 4,                    // days to grow
    "RegrowthTime": -1,                 // days to regrow, -1 if it doesn't
    "Seasons": "spring",                // space separated
    "SalePrice": 0,                     // overrides the harvest's price when > 0
    "PurchasePrice": 20,                // seed price when > 0
    "MinimumHarvests": 1,
    "MaximumHarvests": 1,
    "MaxHarvestsIncreasePerFarmingLevel": 0,
    "ExtraHarvestChance": 0.0,
    "HasQuality": true,                 // affected by quality
    "AcceptsFertilizer": true,          // false ignores fertilizer entirely: no speed, quality or cost
    "IsPaddyCrop": false                // grows faster near water
  }
}
```

You can also edit the mod's own `assets/ManualCrops.json` and `assets/SeedPrices.json` files directly. Content Patcher
edits made while a save is loaded (to `ManualCrops`, `Data/Crops`, `Data/FruitTrees` or `Data/WildTrees`) apply from
the next calculation (or the next day).

### C# API

```csharp
var api = Helper.ModRegistry.GetApi<IProfitCalculatorApi>("6135.ProfitCalculator");
api.AddCrop(seedItemId, harvestItemId, growthDays, regrowDays, seasons); // add or replace
api.RemoveCrop(seedItemId);                                             // remove an API crop
api.SetSeedPrice(seedItemId, price);                                    // negative clears it
```

Copy [`apis/IProfitCalculatorApi.cs`](https://github.com/6135/StardewValleyMods/blob/master/ProfitCalculator/apis/IProfitCalculatorApi.cs)
into your project.

### Changing the screens

The calculator's screens are [UI Framework data](UI-Framework-Content-Pack-Guide) (`assets/ui.json`), so a Content
Patcher pack can restyle or extend them by editing `Mods/6135.UIFramework/Menus` entries
`6135.ProfitCalculator/main`, `6135.ProfitCalculator/results` and `6135.ProfitCalculator/results-machine`.

For the full set of fields, edit the `ManualCrops` asset rather than using the API.

## Changelog

### 2.1.0

- The calculator's screens (settings, results and machine results) are now UI Framework data in `assets/ui.json`
  instead of C# code; the C# side only supplies what it computes (the settings model, produce types, result rows, the
  Calculate / Reset commands and the translation and formatting functions).
- Results show each crop's own sprite, and hovering any part of a row (including the sprite) shows its details.
- Split-screen: each player has their own settings and results.
- One broken (usually modded) plant is skipped and logged instead of stopping the whole calculation.
- Content Patcher edits to crops, trees, shops, machines, `ManualCrops` and `SeedPrices` made while a save is loaded
  now apply without reloading the save.
- Fixed the farming-level bonus to the maximum harvest (`HarvestMaxIncreasePerFarmingLevel`); vanilla crops are
  unaffected.
- The default Max money is the player's own wallet when the farm uses separate wallets.
- `"AcceptsFertilizer": false` on a manual crop now ignores fertilizer entirely (quality and cost too).
- API: `SetSeedPrice(id, -1)` restores the shop price in the loaded save; `AddCrop` / `RemoveCrop` update the machine
  list right away.
- The tooltip delay option says its unit (frames, 60 = 1 second); French translations for the tree and machine
  features.
- Requires UI Framework 1.8.0 or later.
- Removed: the old C# screens, the `UseDataUI` option that switched between them, the unused manual crop fields
  `IsRaisedCrop` / `IsBushCrop` / `IsGiantCrop` (ignored if present), and several unused `Utils` helpers.
