# FAQ and Troubleshooting

## Where do I find the SMAPI log?

The SMAPI console window shows it live. To share it, upload `ErrorLogs/SMAPI-latest.txt` (in your
`%appdata%/StardewValley` folder on Windows) at [smapi.io/log](https://smapi.io/log) and attach the link to your
[issue](https://github.com/6135/StardewValleyMods/issues).

## A mod doesn't load

- Check the mod folder is directly inside `Mods` (`Mods/ProfitCalculator/manifest.json`, not
  `Mods/ProfitCalculator/ProfitCalculator/manifest.json`).
- Check its requirements are installed (see [Installing Mods](Installing-Mods)). SMAPI says in red which one is
  missing.
- Make sure you run the game through SMAPI on Stardew Valley 1.6.

## Profit Calculator

**F8 does nothing.** Profit Calculator needs [UI Framework](UI-Framework): check the log for "UI Framework is not
installed". Also check that another mod isn't using F8; you can change the key in Generic Mod Config Menu.

**The results say no crop can be planted.** No crop can be harvested before the season ends with those settings.
Try an earlier day, turn on **Cross season**, or pick **Greenhouse**.

**A profit looks too high for a machine.** Machines are treated as unlimited: the calculator assumes you can process
every harvest. See [Known limits](Profit-Calculator#known-limits).

## UI Framework

**How do I change how the menus look?** Pick a theme and text size in Generic Mod Config Menu (UI Framework page), or
run `ui_theme dark` in the console. See [Themes](UI-Framework#themes).

**A window is in the wrong place or too small.** Drag it back, or run `ui_layout_reset` to forget every window
position for the current save.

**A menu doesn't open during a cutscene or dialogue.** Menus wait until you're free to move, then open.

**Nothing on screen reacts to a controller.** Turn on "Controller-style menus" (snappy menus) in the game options;
the D-pad then moves between controls.

## For mod authors

**My data menu doesn't show up.** Run `ui_validate` in the console: it lists every problem with the exact path
(`Menus["Your.Pack/main"].Children[2](#ok).Width: ...`) and "did you mean" hints. `ui_data` shows which menus were
built. See the [Content Pack Guide](UI-Framework-Content-Pack-Guide).

**Some characters show up as hearts or arrows.** Stardew's font draws `<`, `>` and `$` as special symbols. Reword
the text to avoid them.

**My tile action doesn't work.** A tile `Action` needs an existing tile on the `Buildings` layer; a `TouchAction` on
the `Back` layer works anywhere the player can walk. See
[Events, actions, queries and tokens](UI-Framework-Content-Pack-Guide#events-actions-queries-and-tokens).

**Building fails because the DLL is in use.** The game locks the mod's DLL while it's running. Close it, or build with
`-p:EnableModDeploy=false`. See [Building from Source](Building-from-Source).
