# Various Coal Ores + Extras

Adds coal ore variations to the mines, making coal much easier to find, plus three extra nodes.

Original mod **Various Coal Ores** by **Dojando**: all credit goes to them, assets included. This version updates it to
use Item Extensions Framework.

[Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/21507)

## What's in it

| Node | Where | Drops |
|------|-------|-------|
| Coal stone | Floors 1–39 and the Skull Cavern | Coal |
| Ice coal stone | Floors 40–79 (the frozen levels) | Coal |
| Lava coal stone | Floors 80–120 (the lava levels) | Coal |
| Pure coal node | Every level | Extra coal |
| Mudstone | Floors 1–39 | Clay, with a chance of an actual Mudstone |
| Obsidian | Floors 81+ and the Skull Cavern | Obsidian, with a 1 in 10 chance of a diamond |
| Prismatic stone | Floors 100+ and the Skull Cavern | A prismatic shard |

The coal stones come in stone, ice and lava looks so they match the floor you're on. The extra nodes are inspired by
"Gems and Ore Nodes".

## Install

1. [SMAPI](https://smapi.io), [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915) and
   [Item Extensions Framework](https://www.nexusmods.com/stardewvalley/mods/20357).
2. Optional: [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098) for in-game settings.
3. Drop the mod into `Stardew Valley/Mods`.

## Settings

Each setting is the share of stones on those floors that become that node: **0.00** means it never spawns, **1.00**
means every stone becomes one (0.05 = 5% of stones). Change them in Generic Mod Config Menu, or in the mod's
`config.json` after the first launch.

| Setting | Default | Floors |
|---------|---------|--------|
| **Normal coal** | | |
| `SpawnFreqCoal0To20` | 0.07 | 1–20 |
| `SpawnFreqCoal0To39` | 0.08 | 21–39 |
| `SpawnFreqCoal0To999` | 0.10 | 121+ (Skull Cavern) |
| **Ice coal** | | |
| `SpawnFreqIceCoal40to59` | 0.08 | 40–59 |
| `SpawnFreqIceCoal60to69` | 0.10 | 60–69 |
| `SpawnFreqIceCoal70to79` | 0.12 | 70–79 |
| **Lava coal** | | |
| `SpawnFreqLavaCoal80to100` | 0.15 | 80–100 |
| `SpawnFreqLavaCoal100to120` | 0.20 | 100–120 |
| **Pure coal** | | |
| `SpawnFreqPureCoal1to39` | 0.01 | 1–39 |
| `SpawnFreqPureCoal40to80` | 0.03 | 40–80 |
| `SpawnFreqPureCoal81to119` | 0.05 | 81–119 |
| `SpawnFreqPureCoal120to999` | 0.07 | 120+ (Skull Cavern) |
| **Prismatic stone** | | |
| `SpawnFreqPrisStone100To110` | 0.01 | 100–110 |
| `SpawnFreqPrisStone111To120` | 0.03 | 111–120 |
| `SpawnFreqPrisStone121To999` | 0.10 | 121+ (Skull Cavern) |
| **Obsidian** | | |
| `SpawnFreqObsidian81To119` | 0.03 | 81–119 |
| `SpawnFreqObsidian120To999` | 0.05 | 120+ (Skull Cavern) |
| **Mudstone** | | |
| `SpawnFreqMudStone1To39` | 0.15 | 1–39 |

> **Tip:** floors above 120 are the Skull Cavern. Values finer than 0.01 (like 0.005) work too when you edit
> `config.json` by hand.
