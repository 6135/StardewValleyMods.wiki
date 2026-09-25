# UI Framework

A shared library that other mods use to build their menus: labels, buttons, inputs, dropdowns, lists, data grids, forms, rich tooltips, HUD widgets and toasts. It does nothing on its own; install it when a mod (such as [Profit Calculator](Profit-Calculator)) lists it as a requirement.

Every menu built with it gets the same extras for free: themes, windows you can move, collapse and resize, text scaling, screen reader support and notifications.

> **Building a mod with it?** Read the [Content Pack Guide](UI-Framework-Content-Pack-Guide) (menus written as Content Patcher JSON, no C#), the [C# Guide](UI-Framework-CSharp-Guide) and the [API Reference](UI-Framework-API-Reference). Working examples: [UI Framework Examples](UI-Framework-Examples).

## Installation

1. Install [SMAPI](https://smapi.io) 4.x (Stardew Valley 1.6 or later).
2. Optionally install [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098) to edit the
   settings in-game.
3. Unzip the mod into `Stardew Valley/Mods` so that `Mods/UIFramework/manifest.json` exists.
4. Run the game through SMAPI.

## Configuration

The mod creates `Mods/UIFramework/config.json` on first launch. All options are also exposed through Generic Mod
Config Menu when it is installed.

| Key               | Default     | Description                                                                                                                                                                                 |
|-------------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `TooltipDelayMs`  | `400`       | How long (milliseconds) the cursor must rest on an element before its tooltip appears.                                                                                                      |
| `DebugOverlay`    | `false`     | Draw the bounds and ids of every element in framework menus (for mod authors).                                                                                                              |
| `LogCallbacks`    | `false`     | Write a trace log line every time a consumer mod's callback is invoked (for mod authors).                                                                                                   |
| `PseudoLocalize`  | `false`     | Accent and pad every string framework menus draw (`Calculate` becomes `[Çálçúláté~~~]`) so mod authors can spot text that overflows before it is translated.                                 |
| `Theme`           | `"default"` | Name of the theme every framework menu uses (see [Themes](#themes)).                                                                                                                        |
| `TextScale`       | `1.0`       | Multiplier (0.75-2.0) for all text in framework menus; layout grows with it.                                                                                                                |
| `ReducedMotion`   | `false`     | Disable animation: the text caret stays solid instead of blinking. Hover tints and dropdowns are already instant; custom components can read `ReducedMotion` from the API to honour it too. |
| `InspectorHotkey` | `"F10"`     | SMAPI keybind list that toggles the in-game inspector while a framework menu is open (for mod authors; empty = none). See [Inspector and debug console](UI-Framework-CSharp-Guide#inspector-and-debug-console).      |

A mod that uses the framework can override the tooltip delay for its own menus; the config value is the default.

## Themes

A theme restyles every menu built with the framework at once: text / hover / disabled colors, the box textures (or a
solid fill with a thick border), spacing scale, font scale, text shadow, scrollbar tint and the click / hover / open /
close sounds. Four themes ship with the mod: `default` (vanilla), `dark`, `high-contrast` (black boxes, yellow text,
thick borders) and `colorblind` (blue / orange cues instead of the wheat hover tint). Pick one in Generic Mod Config
Menu, with `ui_theme <name>` in the console, or by editing `Theme` in `config.json`.

Themes live in the data asset `Mods/6135.UIFramework/Themes` (a dictionary of theme name → theme data, defaults in
`assets/themes.json`), so a Content Patcher pack can add or edit themes:

```json
{
  "Format": "2.0.0",
  "Changes": [
    {
      "Action": "EditData",
      "Target": "Mods/6135.UIFramework/Themes",
      "Entries": {
        "midnight": { "TextColor": "#DDE6FF", "BoxTint": "#404860", "HoverColor": "#8FB4FF", "ScrollbarTint": "#8FB4FF" }
      }
    }
  ]
}
```

Every field is optional (unset = vanilla): `TextColor`, `DisabledTextColor`, `HoverColor`, `BoxTint`, `BoxFill`,
`BorderColor`, `ScrollbarTint` (colors as `#RRGGBB`, `#RRGGBBAA`, `R,G,B[,A]` or an XNA color name such as `Wheat`),
`BorderThickness` (pixels, used with `BoxFill`), `BoxTexture` / `BoxSource`, `ButtonTexture` / `ButtonSource`,
`TextBoxTexture` (game asset names plus an optional `x,y,w,h` 3x3 tile region), `SpacingScale`, `FontScale`,
`ShadowEnabled`, `ClickSound`, `HoverSound`, `OpenSound`, `CloseSound` (cue names; an empty string is silent).
Edits apply live when the asset is invalidated. Styles a mod sets on its own elements always win over the theme.

## Accessibility

- **Screen reader**: when [Stardew Access](https://www.nexusmods.com/stardewvalley/mods/16205) (1.6.2+) is installed,
  framework menus announce the menu title on open, the focused element when focus moves ("Button: OK",
  "Checkbox: Pay for seeds, checked", "Dropdown: Spring", ...), value changes on the focused element, selected list
  rows, and the element under the cursor once it rested there for the tooltip delay. Mods can override the spoken
  text per element with `AccessibleName` and speak their own text with `Announce`.
- **Text scaling**: `TextScale` (or a theme's `FontScale`) scales every label, button, input and dropdown; text boxes
  and dropdown rows grow to fit.
- **Reduced motion** and the **high-contrast** theme: see above.

## Console commands

Type these in the SMAPI console. The ones marked *(mod authors)* are diagnostics described under
[Inspector and debug console](UI-Framework-CSharp-Guide#inspector-and-debug-console).

| Command                                | Effect                                                                                                                                              |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `ui_theme`                             | List the available themes and the active one.                                                                                                       |
| `ui_theme <name>`                      | Switch every framework menu to that theme and save it in `config.json`.                                                                             |
| `ui_toast [text]`                      | Show a test notification in the bottom-left corner (default text when omitted).                                                                     |
| `ui_layout_reset`                      | Forget every window position / size / collapsed state you changed in the current save.                                                              |
| `ui_debug`                             | Toggle the debug overlay (element bounds and ids) for the current session. *(mod authors)*                                                          |
| `ui_pseudoloc`                         | Toggle pseudo-localization (accented, padded strings in every framework menu) for the current session. *(mod authors)*                              |
| `ui_inspect`                           | Toggle the in-game inspector (hover elements to see their layout; the info panel lists the editing keys). *(mod authors)*                           |
| `ui_list`                              | List the open framework menus: consumer, menu id, host type (`active` / `child`) and element count. *(mod authors)*                                 |
| `ui_dump [<consumerId> <menuId>]`      | Print the element tree of a menu (also `<consumerId>/<menuId>`; the most recently opened one without arguments). *(mod authors)*                    |
| `ui_find <text>`                       | List every element of the open menus whose id contains the text. *(mod authors)*                                                                    |
| `ui_perf on\|off\|show`                | Per-menu timing of the last 60 frames. *(mod authors)*                                                                                              |
| `ui_export [<consumerId> <menuId>] [json]` | Export a menu as C# builder code (or data-menu JSON with `json`) to the log, `Mods/UIFramework/export` and the clipboard. *(mod authors)* |
| `ui_slots`                             | Print the extension slots of every open framework menu (hints and contributors). *(mod authors)*                                                    |
| `ui_composites`                        | List the composite components defined through the framework. *(mod authors)*                                                                        |
| `ui_open <owner/menu> [force]`         | Open a framework menu (data or C#); without `force` it waits until the player is free. *(mod authors)*                                              |
| `ui_close [<owner/menu>]`              | Close a framework menu (the topmost open one without arguments). *(mod authors)*                                                                    |
| `ui_data`                              | List the data menus and HUDs, data composites and contributions with their status and message counts, the defined sprites, the C# hooks and the imported data. *(mod authors)* |
| `ui_validate [<owner/menu>]`           | Re-read the data assets and print every validation message (path-qualified). *(mod authors)*                                                        |
| `ui_reload`                            | Re-read the data assets (and files imported with `ImportDataFile`) now and rebuild the entries that changed (open menus stay open). *(mod authors)* |
| `ui_schema`                            | Write JSON Schemas of the data format to `Mods/UIFramework/schema` (editor autocomplete). *(mod authors)*                                           |
| `ui_state [list\|get\|set\|reset] ...` | List, read, write or reset the state of data UIs (`menu[owner/menu].x`, `session[owner].x`, `config[owner].x`...). *(mod authors)*                 |

The bundled example mod adds `ui_demo` (open its demo menu) and `ui_hud` (toggle its HUD widget) when it is
installed.

## Moving, collapsing and resizing windows

Every framework window can be adjusted by the player (unless the mod that owns it opted out):

- **Move** it by dragging its title banner or the top border of the box.
- **Collapse** it to its title strip with the arrow button next to the close button; click again to expand.
- **Resize** a window by dragging the dotted grip in the bottom-right corner. It gets narrower until its content
  can't shrink any further (text wraps, rows of buttons move onto a second line, wide columns shrink), and shorter
  down to a few rows; content that no longer fits scrolls. Windows with a fixed size always have the grip; windows that fit their content have it only when the mod
  allows it.
- Interactive HUD widgets (small overlays some mods draw during play) can be dragged the same way.

Positions, sizes and collapsed states are stored in the save file (host player only; farmhands keep them for the
session) and restored the next time the window opens. `ui_layout_reset` clears them.

## Notifications

Mods that use the framework can show short notifications ("toasts") in the bottom-left corner of the screen, with
or without an icon. At most five are shown at once; each fades in, stays for a few seconds and fades out, and older
ones slide up when a newer one arrives. They stay visible on top of menus.

## Compatibility

- Stardew Valley 1.6+, SMAPI 4.0.0+ (`MinimumApiVersion` in the manifest).
- Works in single player, multiplayer and split-screen.
- No Harmony patches. The mod only reacts to SMAPI events and to the menus it opens itself.
- Textures come from the vanilla content pipeline (`LooseSprites/textBox`, `Game1.mouseCursors`,
  `Game1.menuTexture`) plus a bundled `assets/text_box_small.png`, so Content Patcher packs can retexture them.

## Changelog

### 1.8

- Players: clicking a button, checkbox, dropdown or slider no longer leaves it highlighted, and one Escape closes the
  menu; Tab and the arrow keys still show where focus is. A centered window no longer jumps when its content grows or
  shrinks (a line shown on hover, a tab switch). Hovering any part of a list or grid row shows the row's tooltip.
- Content pack authors: `ShowOverMenus` keeps a HUD widget visible on top of open menus; named tooltips
  (`Owners` > `Tooltips`, used with `{ "From": "name" }`); an image's `Sprite` can change per row (`${row.sprite}`).
- Players: resizing a window now lets it get narrower down to what its content needs; before, a window with
  stretched content (grids, full-width rows) could not be made narrower at all. Grabbing the resize grip no longer
  enlarges a window on its own. In narrow windows, rows of buttons move onto a second line, form labels wrap
  instead of pushing controls past the edge, text is never cut off just to make room (only when the screen itself
  is too small), a long title is shortened with "...", and lists and data grids no longer draw outside their box.
- Mod authors: `Resizable` (C# and data, default off) lets players resize a window that fits its content, not just
  fixed-size ones; `IUICustomComponent.MinimumWidth` (new, required) reports a custom component's narrowest width; `Wrap` on stacks (C# `IUIStack.Wrap`, data `"Wrap": true` on `Stack` / `Repeat` / `Outlet`) lets a row flow onto new lines (slots too: `IUISlot.Wrap`); `MinWidth` / `MaxWidth` on every element; `Shrink` lets a button, checkbox, dropdown or label shorten its text with "..." in narrow spaces; `IUIHud.ShowOverMenus`; `ImportData` / `ImportDataFile` build the menus before returning, so
  `GetMenu` and `BindToggleHotkey` work right after the import. `ImportDataFile` now takes a full path
  (`Path.Combine(helper.DirectoryPath, "assets/ui.json")`); relative paths are no longer resolved.
- Fixes: framework trigger actions no longer report "failed" after they succeeded (buttons stopped responding after
  the first click); UI Framework now lists Content Patcher as an optional dependency, so its token is accepted.

### 1.3 to 1.7

- Content pack authors: data-driven UIs. Menus, HUD widgets, settings screens, reusable templates and components, and
  additions to other mods' menus, all written as Content Patcher data, with live expressions, named state (including
  per-save and cross-save settings), trigger actions, game state queries and hot reload (`patch reload` keeps an open
  menu open).
- Mod authors: keep your screens in JSON and offer your code to data by name (commands, functions, row sources,
  models, draw hooks, composites); export any menu, C# or data, as JSON from the inspector.

### 1.2

- Mod authors: an item element (and a tooltip row) that draws an actual item instance, so flavored goods like
  Starfruit Wine or Blueberry Jelly show their real colors.
- Players: dropdowns with more choices than fit now show a small scrollbar, so it's clear the list scrolls.

### 1.1

- Players: four themes (`default`, `dark`, `high-contrast`, `colorblind`; content packs can add more), text scaling
  and reduced motion, screen reader announcements through Stardew Access, windows you can drag, collapse and resize
  (remembered per save), and toast notifications.
- Mod authors: extension slots so other mods can add UI to your screens, shareable composite components, a
  sortable / filterable data grid, signals and auto-generated forms with undo / redo, rich text and rich tooltips,
  HUD widgets, and an in-game inspector that exports a menu as C# code.
