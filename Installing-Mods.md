# Installing Mods

Every mod here runs on **Stardew Valley 1.6** through **[SMAPI](https://smapi.io)**, the community mod loader.

## 1. Install SMAPI

Follow the [SMAPI install guide](https://stardewvalleywiki.com/Modding:Installing_SMAPI_on_Windows). From then on,
start the game through SMAPI (Steam does this automatically once SMAPI is installed).

## 2. Install what the mod needs

Each mod's page lists its requirements. At a glance:

| Mod | Requires | Optional |
|-----|----------|----------|
| Profit Calculator | UI Framework | Generic Mod Config Menu, Custom Bush |
| UI Framework | – | Generic Mod Config Menu, Content Patcher, Stardew Access |
| Various Coal Ores | Content Patcher, Item Extensions Framework | Generic Mod Config Menu |
| Pizza Nodes | Content Patcher, Item Extensions Framework | Generic Mod Config Menu |
| Sweet Mines | Content Patcher, Item Extensions Framework | – |
| Adjustable Fertilizer | Content Patcher | Generic Mod Config Menu |

Links:
[Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) ·
[Item Extensions Framework](https://www.nexusmods.com/stardewvalley/mods/20357) ·
[Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098) ·
[Stardew Access](https://www.nexusmods.com/stardewvalley/mods/16205)

> **Tip:** Generic Mod Config Menu (GMCM) is optional everywhere, but it lets you change settings from the title
> screen or the in-game options instead of editing `config.json` by hand.

## 3. Install the mod

Unzip the download into `Stardew Valley/Mods`, so that you end up with, for example,
`Mods/ProfitCalculator/manifest.json`. Mod managers such as Vortex do this for you.

## 4. Check it loaded

Start the game and look at the SMAPI console: each mod prints its name when it loads, and problems are shown in red.
If something is wrong, see [FAQ and Troubleshooting](FAQ-and-Troubleshooting).
