# UI Framework: Content Pack Guide

Write menus, HUD widgets, settings screens and reusable components as **Content Patcher JSON**: no C# needed. The [UI Framework Examples](UI-Framework-Examples) page walks through a complete pack that uses most features below.

Every screen can also be written as **JSON data** instead of C#. A Content Patcher pack edits the
framework's data assets, and the framework builds each entry through its owner's own API instance: the same
components, layout, themes, player layout, accessibility and inspector as a C# menu. Nothing about the result is
second class. A C# mod can pick either half, or mix them: keep its UIs in JSON and hand code (commands, functions, row
sources, draw hooks, models, composites) to data by name.

- Text, number and bool getters become literals, Content Patcher tokens (resolved at patch time) or live
  `${expressions}`.
- Get/set pairs, signals and computeds become **named state** (`"Bind": "config.volume"`).
- Event handlers become **action lists** of trigger action strings, with game state query `Condition`s.
- Genuine code (custom drawing, custom components, data computed in C#) is registered once by a C# mod and
  **referenced by name** from any pack.

The [example pack](UI-Framework-Examples#the-content-pack-example) is a complete pack that uses most features below.

## Getting started (Content Patcher pack)

1. Make a Content Patcher pack whose manifest depends on the framework:

   ```json
   "Dependencies": [ { "UniqueID": "6135.UIFramework", "MinimumVersion": "1.8.0" } ],
   "ContentPackFor": { "UniqueID": "Pathoschild.ContentPatcher" }
   ```

2. Add a menu to `Mods/6135.UIFramework/Menus`. Keys are `<owner>/<menu id>`; the owner must be a loaded mod or
   content pack, usually your own `{{ModId}}`:

   ```json
   {
     "Format": "2.0.0",
     "Changes": [
       {
         "Action": "EditData",
         "Target": "Mods/6135.UIFramework/Menus",
         "Entries": {
           "{{ModId}}/hello": {
             "Title": "{{i18n:hello.title}}",
             "Hotkey": "F6",
             "State": { "clicks": 0 },
             "Children": [
               { "Id": "text", "Label": "Clicked ${menu.clicks} times on day ${game.day}" },
               { "Id": "click", "Button": "Click me", "OnClick": "6135.UIFramework_AddState menu.clicks 1" },
               { "Id": "gift", "Button": "Take 100g", "Enabled": "menu.clicks >= 3", "OnClick": [ "AddMoney 100", "6135.UIFramework_CloseMenu" ] }
             ]
           }
         }
       }
     ]
   }
   ```

3. Open it with its `Hotkey`, with `ui_open {{ModId}}/hello` in the console, from any trigger action
   (`6135.UIFramework_OpenMenu <owner>/hello`: `Data/TriggerActions`, mail, dialogue, another UI's button) or from a
   map tile (`Action 6135.UIFramework_OpenMenu <owner>/hello`).
4. Iterate: edit the JSON and run `patch reload <pack id>`. Only changed entries rebuild, in place, so an open menu
   stays open. `ui_validate` prints every problem with its path (`Menus["Owner/hello"].Children[1](#click).Width: ...`
   plus "did you mean" hints). A broken entry never stops the others from loading.

A long definition can live in its own file: load it with Content Patcher `Load` (e.g. `Mods/{{ModId}}/UI/Main`) and
set `"From": "Mods/{{ModId}}/UI/Main"` on the entry; the entry's own fields override the file's. Content Patcher
tokens are not applied inside loaded files, so use `loc()` / `token()` for text there. Run `ui_schema` and point VS
Code's `json.schemas` (or a `"$schema"` member) at `Mods/UIFramework/schema/menu.schema.json` for autocomplete and
validation while you type.

## Assets

| Asset (`Mods/6135.UIFramework/...`) | Key                        | Contents                                                                                     |
|-------------------------------------|----------------------------|----------------------------------------------------------------------------------------------|
| `Menus`                             | `<owner>/<menu id>`        | Menu options, state, events and the element tree                                             |
| `Huds`                              | `<owner>/<hud id>`         | HUD widgets                                                                                  |
| `Owners`                            | `<mod id>`                 | Per-owner settings: `TooltipDelayMs`, `DefaultStyle`, style `Classes`, global `Hotkeys`, `Templates`, `Tooltips`, `SharedState` |
| `Sprites`                           | `<owner>/<name>`           | Named images: `Texture`, `Source`, `Border` (3x3 box), `Scale`, `Tint`                        |
| `Composites`                        | `<ModId>.<Name>` (global)  | Data composites, usable from data and from C# `AddComposite`                                  |
| `Contributions`                     | `<contributor>/<name>`     | Slot contributions, event subscriptions and decorations for another mod's menu              |
| `TextBoxSmall` (texture)            |                            | The bundled small text box, for input `Texture` fields                                       |

A C# mod's `ImportData` / `ImportDataFile` JSON is the base layer of these assets, so packs can patch it too. Any pack
can patch another pack's menu field by field: Content Patcher `TargetField` reaches nested elements through their
`Id`s. Elements without an `Id` get `<parent>.<index>` with a warning, because patches cannot target them reliably.

**Collision rule.** A menu (or HUD, or composite) a C# mod created with the same owner and id wins: the data entry is
skipped with a warning. When C# destroys a data menu (`DestroyMenu`), the entry is built again on the next reload
unless a C# menu took its key.

## Menus, HUDs, owners and sprites

**Menu entry fields:**

| Field(s)                                                                  | Meaning                                                                        |
|---------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| `Title`, `Width`, `Height`, `ShowCloseButton`, `Modal`, `DimBackground`, `Anchor`, `X`, `Y`, `DrawBox`, `Padding`, `CloseOnEscape`, `PlayerLayout`, `Resizable` | The `IUIMenuOptions` of the menu |
| `Horizontal`, `Spacing`, `Alignment`                                      | The root stack                                                                 |
| `DefaultButton`, `CancelButton`                                           | Element ids for Enter / Escape                                                 |
| `Hotkey`                                                                  | A toggle keybind (`"LeftControl + F8"`); it respects `Condition` and, when the player is busy, waits until they are free |
| `Condition`                                                               | A game state query checked whenever data opens the menu                        |
| `State`, `StateLifetime`, `Computed`, `Watch`, `Sources`                  | See [State](#state-scopes) and [Collections](#collections)                    |
| `Templates`, `Expose`, `Commands`                                         | See [Templates and composites](#templates-and-composites) and [Contributions](#contributions-and-decorations) |
| `OnOpen`, `OnClose`, `OnScroll`, `OnUpdate` + `UpdateIntervalMs`, `Keys`  | Events (action lists)                                                          |
| `Children`                                                                | The element tree                                                               |
| `From`                                                                    | A loaded file holding (part of) the definition                                 |

**HUD entry fields** (`Huds`): `Anchor`, `X`, `Y`, `Width`, `Height`, `DrawBox`, `Opacity`, `Interactive`, `ShowOverMenus`,
`Horizontal`, `Spacing`, `Alignment`, `Visible` (initial, per player), `ShowWhen` (a live expression), `Hotkey`,
`State`, `Sources`, `Computed`, `Watch`, `OnUpdate` + `UpdateIntervalMs` and `Children`. Edits rebuild a HUD in place
and keep the position the player dragged it to.

**Owner entry fields** (`Owners`): `TooltipDelayMs`, `DefaultStyle` (a style of literal values: `${...}` in it is
evaluated once, with a warning), `Classes` (named styles used by `"Class": "header big"`, merged in order before the
inline `Style`), `Hotkeys` (`{ "id": { "Keys": "LeftControl + J", "Condition": "...", "Actions": [ ... ] } }`),
`Templates`, `Tooltips` (see [Rich tooltips and forms](#rich-tooltips-and-forms)) and `SharedState`: other mods' and
packs' data may write this owner's `config.*` / `player.*` values (`config[owner].x`) only when it is `"true"`;
without it only the owner's own data can (C#, the console and trigger actions outside a UI are not restricted). The
owner of a hybrid mod shares one context between C# and data: a field set here overrides the C# `SetTooltipDelay` /
`SetDefaultStyle`, a field left out keeps the C# value, and removing the entry restores it.

**Styles** (`Style`, `DefaultStyle`, `Classes`): `Font` (`small`, `dialogue`, `tiny`), `TextColor`, `HoverColor`,
`BoxTexture`, `BoxSource`, `BoxScale`, `Padding`, `TextShadow`, `ClickSound`, `HoverSound`. Colors are `#RRGGBB`,
`#RRGGBBAA`, `R,G,B[,A]` or a color name. `Padding` is only read by `Panel`, and the box fields (`BoxTexture`,
`BoxSource`, `BoxScale`) only by `Panel` and `Button`; containers pass their style on to their children, and
`ui_validate` warns when a leaf element (a label, input, image...) sets a field it does not draw with. A `TextColor`
from a style or class replaces the theme's text color (disabled text is drawn at half of it).

**Image references** work everywhere a texture is taken (`Image`, button `Icon`, input `Texture`,
`Style.BoxTexture`, toasts, tooltip icons):

| Reference                               | Image                                                                               |
|-----------------------------------------|-------------------------------------------------------------------------------------|
| `sprite:<owner>/<name>`                 | An entry of `Sprites` (another pack can reskin a UI by editing only that asset)     |
| `item:(O)24`                            | An item's sprite                                                                    |
| `asset:Maps/springobjects@0,0,16,16`    | A texture asset with an optional source rectangle                                   |

## Elements

An element is an object with a `Type`, an `Id` and the fields of that type; containers hold `Children`. Field names
are the C# API's names, and every field that takes a value also takes an expression (see [Values](#values-expressions-and-functions)).

| Type                                                        | Type-specific fields                                                                       |
|-------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `Stack`                                                     | `Horizontal`, `Spacing`, `Alignment`, `Wrap` (a row flows onto new lines when it runs out of width) |
| `Grid`                                                      | `Columns`, `Rows` (track strings: `"auto, *, 120"`), `ColumnSpacing`, `RowSpacing`          |
| `Panel`                                                     | `DrawBox`, `Padding`                                                                       |
| `Canvas`                                                    | children use `X`, `Y`                                                                      |
| `ScrollView`                                                | `ViewportHeight`, `ScrollStep`, `ShowScrollbar`, `OnScroll`                                |
| `Slot`                                                      | `Horizontal`, `Wrap`, `MaxHeight`, `MaxContributions` (an extension slot others contribute to) |
| `Spacer`                                                    | `Line` (draw a divider)                                                                    |
| `Label`                                                     | `Text`, `Font`, `Color`, `Shadow`, `Wrap`, `TextAlign`, `Scale`, `RichText`, `OnLink`, `Shrink`      |
| `Button`                                                    | `Text`, `Font`, `Icon`, `IconScale`, `DrawBox`, `RichText`, `ClickSound`, `HoverSound`, `Shrink`     |
| `Image`                                                     | `Sprite`, `Source`, `Scale`, `Tint`                                                        |
| `ItemImage`                                                 | `Item` (id, item query or an expression giving an item), `Quality`, `Count`, `Stack`, `Scale`, `DrawShadow`, `Alpha`, `Tint` |
| `Checkbox`                                                  | `Label`, `Value`, `Bind`, `ClickSound`, `OnValueChanged`, `Shrink`                                   |
| `TextInput`                                                 | `Value`, `Bind`, `Placeholder`, `MaxLength`, `Texture`, `Validate`, `OnInvalid`, `OnValueChanged`, `OnSubmit` |
| `NumberInput`                                               | `Value`, `Bind`, `Min` (default 0), `Max` (default 999,999), `Step` (1), `Clamp` (default on), `Decimals`, `Texture`, `Validate`, `OnInvalid`, `OnValueChanged`, `OnSubmit` |
| `Dropdown`                                                  | `Value`, `Bind`, `Choices`, `Labels`, `MaxVisible`, `ChoicesSource`, `ChoiceValue`, `ChoiceLabel`, `OnValueChanged`, `OnScroll`, `Shrink` |
| `Slider`                                                    | `Value`, `Bind`, `Min` (default 0), `Max` (default 100), `Step`, `OnValueChanged`          |
| `Switch`                                                    | `Switch` (an expression); children carry `Case`                                            |
| `Repeat`, `List`, `DataGrid`                                | See [Collections](#collections)                                                            |
| `Form`                                                      | See [Rich tooltips and forms](#rich-tooltips-and-forms)                                    |
| `Composite`, `Outlet`, a template name, a dotted name       | See [Templates and composites](#templates-and-composites)                                  |

**Every element** also takes `Condition` (a game state query, checked when the menu opens and on `_Refresh`; the
element is hidden while it fails), `Visible`, `Enabled`, `Tooltip`, `TooltipTitle`, `RichTooltip`, `Tag`, `Sealed`,
`AccessibleName`, `Margin` / `MarginLeft` / `MarginTop` / `MarginRight` / `MarginBottom`, `Width`, `Height`, `MinWidth`, `MaxWidth`,
`HorizontalAlign`, `VerticalAlign`, `X` / `Y` (in a canvas), `Row` / `Column` / `RowSpan` / `ColumnSpan` (in a grid),
`Style`, `Class`, the events `OnClick`, `OnRightClick`, `OnHover`, `OnHoverEnd`, `OnFocus`, `OnBlur`, `Keys`, the
structure fields `If`, `Case`, `With`, `Out`, the draw hooks `DrawExtra` / `DrawOverlay` and `Outlet`.

**Shorthands:**

| Shorthand                                   | Meaning                                                                         |
|---------------------------------------------|---------------------------------------------------------------------------------|
| `{ "Label": "Hello" }`                      | A label; likewise `"Button": "OK"`, `"Checkbox": "Enabled"`, `"Image": "sprite:..."` |
| `"Margin": "8"` / `"8,4"` / `"l,t,r,b"`     | All sides / horizontal, vertical / each side                                    |
| `"Cell": "row,col"`, `"Span": "rows,cols"`  | Grid placement                                                                  |
| `"Choices": "a, b, c"`                      | A comma-separated list (or a JSON array)                                        |

**Structure:**

- `"If": "menu.showDetails"` builds the element only while the expression holds (rebuilt when it changes);
  `Visible` keeps it built and only hides it.
- `{ "Switch": "menu.tab", "Children": [ { "Case": "general", ... }, { "Case": "*", ... } ] }` shows one page.
  Pages are built the first time they are shown, which suits tabs.
- `"With": "config"` narrows the scope: inside, `.volume` means `config.volume` (in `Bind`, `If` and `${...}`).

## Values, expressions and functions

- **Text** interpolates `${expr}` live (re-evaluated when what it reads changes); `$:{expr}` is evaluated **once per
  open** (cheap, e.g. today's date); `$${` is a literal `${`.
- **Typed fields.** A field whose whole value is one `${...}` keeps the expression's type, and bool / number fields
  also take a bare expression (`"Enabled": "menu.count > 0"`). So **any** property can be dynamic; static values are
  applied once and cost nothing per frame.
- **Content Patcher tokens** (`{{i18n:...}}`, config tokens) resolve first, at patch time, so `${...}` can live in
  i18n strings. Vanilla tokens are explicit (`token('[LocalizedText ...]')`, `loc('Strings/UI:Key')`), because their
  `[...]` syntax collides with rich text.
- **The language** has literals, paths (`menu.x`, `row.item.displayName`, `list[0]`), `+ - * / %`, comparisons,
  `&& || !`, `?:` and string concatenation. Brackets hold an expression (`row[menu.col]`, `list[i]`); only right
  after `menu session player stat config el ctx model` are they a raw key (`menu[Owner/menu].x`, `el[my.id].value`).
  It is sandboxed: no loops, no assignment, no reflection, capped depth and size. Results are cached per screen and
  state change; anything volatile (`gsq`, `hovered`, C# functions and models) is cached once per tick.
- **Formatting.** `format()` precisions are capped at 30 (`F31` is an error); `money()` always formats the English
  way (`1,234g`).

| Functions                  | Names                                                                                           |
|----------------------------|-------------------------------------------------------------------------------------------------|
| Math                       | `round floor ceil min max abs clamp`                                                            |
| Formatting                 | `format money percent`                                                                          |
| Text                       | `len upper lower trim contains replace substring join quote`                                    |
| Conversion                 | `num str bool`                                                                                  |
| Game                       | `gsq(query)` (cached per tick, so `RANDOM` flickers), `token('[...]')`, `loc('Asset:Key')`, `itemName('(O)24')` |
| UI                         | `isOpen('owner/menu')`, `focused(id)`, `hovered(id)`, `bounds(id).width` (`x y width height`)   |
| C#                         | `@ModId/name(args)`: a function a C# mod registered (see [C# bridge](#c-bridge-and-hybrid-mods)) |

## State scopes

State replaces getters / setters, signals and computeds. Values are kept per split-screen player and survive menu
rebuilds and hot reloads. State names are case-insensitive in every scope (`menu.Count` is `menu.count`).
`player.*` and `config.*` are stored as text and read back as a number only when the text is exactly that number's
canonical form (`12`, `0.5`), so text such as `007` or `1.` stays text; `true` / `false` read as flags.

| Root                          | What it holds                                                                                   |
|-------------------------------|-------------------------------------------------------------------------------------------------|
| `menu.x`                      | Per menu. `"StateLifetime": "Open"` on the menu resets it each time the menu really opens (not on `_Refresh` or a hot reload; default `Session`) |
| `session.x`                   | Per owner, until the return to title                                                            |
| `player.x`                    | `Game1.player.modData["<owner>/x"]`: saved, synced, readable by vanilla `PLAYER_MOD_DATA`         |
| `stat.x`                      | The player's stats (vanilla `PLAYER_STAT` / `IncrementStat`)                                     |
| `config.x`                    | Per owner, global across saves (`Mods/UIFramework/data/<owner>.json`): real settings screens     |
| `menu[owner/menu].x`, `session[owner].x`, `player[owner].x`, `config[owner].x` | The qualified forms, usable from anywhere (actions, queries, tokens, other UIs) |

Read-only roots:

| Root                          | What it reads                                                                                   |
|-------------------------------|-------------------------------------------------------------------------------------------------|
| `event.*`                     | The running event: `x y button` (clicks), `old new value index oldIndex` (value changes), `key shift ctrl alt` (keys), `link`, `delta`, `elapsed`, `error`, `name`, `elementId` |
| `self.*`, `el[id].*`          | An element: `id value text visible enabled hovered focused x y width height tag childCount error valid`, plus `selectedIndex selectedValue isOpen` (dropdowns), `scroll maxScroll` (scroll views), `selectedRow selectedRows rowCount firstVisible sortColumn sortDescending` (lists, grids), `dirty canUndo canRedo` (forms), and a composite's exposed values |
| `row.*`, `index`, `<As>`      | The current row of a collection (see [Collections](#collections))                              |
| `args.*`                      | A template's or composite's arguments                                                           |
| `game.*`                      | `money totalMoneyEarned season seasonIndex day dayOfWeek year time worldReady isMainPlayer playerName farmName location weather screen` |
| `ui.*`                        | `theme version reducedMotion textScale`                                                          |
| `ctx.*`                       | Values the menu's owner exposed (C# `Expose*` or data `Expose`)                                  |
| `model.name.Path`, `model[ModId/name].Path` | A C# object exposed with `ExposeModel`, read by reflection                         |
| `@ModId/name`                 | A signal, computed, model or row list exposed from C#                                           |

A menu (or HUD) declares:

- `"State": { "count": 0, "tab": "general" }`: defaults, used only while a value does not exist yet (`$:{...}` allowed;
  arrays and objects are kept as JSON text).
- `"Computed": { "total": "menu.price * menu.count" }`, read as `menu.total`.
- `"Watch": { "menu.count": [ actions ] }`, run on every change with `event.old` / `event.new`.

**Bindings:**

- Inputs are two-way bound: `"Bind": "config.volume"` (default `menu.<Id>`; the input's `Value` is only the default).
- `"Out": { "IsHovered": "menu.hoverOk", "ScrollOffset": "menu.scroll", ... }` writes runtime values into state (keys:
  `IsHovered IsFocused Visible ScrollOffset MaxScroll SelectedIndex SelectedValue SelectedRow Value Text IsOpen X Y
  Width Height`), e.g. to show a detail panel while a button is hovered.

## Events, actions, queries and tokens

**Action lists.** Every event (`OnClick`, `OnValueChanged`, `OnOpen`, `Watch` entries, hotkeys...) takes a trigger
action string, an array of them, or objects `{ "Action", "Condition", "When", "Actions", "Else" }` (`Condition` is a
game state query, `When` an expression). Each entry is interpolated right before it runs
(`"6135.UIFramework_SetState menu.name ${quote(menu.first + ' ' + menu.last)}"`). Vanilla actions (`AddMoney 100`,
`AddMail ...`) and other mods' actions work unchanged, and the UI's scope also reaches actions nested in vanilla `If`.
A failing entry is logged against the owner once. `@ModId/command args` is short for `6135.UIFramework_Invoke`.

**Events that return something:**

- `Keys: [ { "Key": "R", "Ctrl": true, "Shift": false, "Alt": false, "Actions": ... } ]` on elements and menus; a
  key counts as handled when an entry matches.
- `Validate` on text and number inputs is an expression over `event.value`: `false` or a message rejects the value,
  `OnInvalid` runs with `event.error` (also `self.error`).
- `OnUpdate` with `UpdateIntervalMs` (`event.elapsed`); `OnScroll` with `event.delta`.

**Framework actions** (all prefixed `6135.UIFramework_`; they also work from `Data/TriggerActions`, event
`action` commands, mail, dialogue and C# `RunAction`). A trailing `[menu]` defaults to the menu the action runs in:

| Action                                                          | Effect                                                                     |
|-----------------------------------------------------------------|----------------------------------------------------------------------------|
| `OpenMenu <owner/menu> [force]`                                 | Open a menu (data or C#); without `force` it waits until the player is free |
| `OpenMenuAsChild <owner/menu> [parent]`                         | Open it over `parent` (default: the topmost open framework menu)          |
| `CloseMenu [owner/menu]`, `ToggleMenu <owner/menu>`             | Close (default: the topmost open framework menu) / toggle                  |
| `ShowHud`, `HideHud`, `ToggleHud <owner/hud>`                   | A data HUD, per player                                                     |
| `SetState <key> <value...>`, `AddState <key> <n>`, `ToggleState <key>`, `ResetState <key>` / `ResetState menu [owner/menu]` | Change state (numbers and true / false are typed) |
| `ShowToast <text> [ms] [image ref]`, `Announce <text>`, `SetTheme <name>` | Feedback and theme                                               |
| `Focus <id> [menu]`, `ScrollTo <id> <offset\|row\|top\|bottom> [menu]`, `Refresh [menu]`, `SetPosition <x> <y> [menu]`, `ResetLayout [menu]` | Navigation and layout (`Refresh` re-checks `Condition`s and one-time values) |
| `Sort <grid> <column> [desc] [menu]`, `ClearSelection <grid\|list> [menu]`, `Rebuild <element> [menu]` | Collections (`Rebuild` re-reads a source)  |
| `FormSave`, `FormCancel`, `Undo`, `Redo` `[form] [menu]`        | Forms (default: the form the action runs in, else the menu's first)        |
| `Invoke <target> [args...]`                                     | Run a command: `ctx.<cmd>`, then `#<elementId>.<cmd>`, then `<ModId>/<cmd>`, then the scope owner's `<cmd>` |
| `Publish <event> [owner/menu]`                                  | Raise an event to contributors (inside a composite body: the composite's event) |

**Game state queries:** `6135.UIFramework_MENU_OPEN <owner/menu>`, `6135.UIFramework_HUD_VISIBLE <owner/hud>`,
`6135.UIFramework_STATE <key> <value>+` and `6135.UIFramework_STATE_NUMBER <key> <min> [max]`.

**Tokens:**

- `[6135.UIFramework_State <key>]` puts state into dialogue, mail and other tokenizable text.
- With Content Patcher installed, `{{6135.UIFramework/State: <owner>/<key>}}` exposes state to patches (add
  `6135.UIFramework` as a dependency), e.g. `"When": { "6135.UIFramework/State: {{ModId}}/config.showNote": "true" }`,
  so a pack's settings screen can drive its own patches. Its value only changes at Content Patcher's update points
  (day start, location change, `patch update`), not the moment the state changes.

**Map tiles:** `6135.UIFramework_OpenMenu <owner/menu>` is also a tile `Action` and a `TouchAction` (and works in
`Data/Buildings` `ActionTiles`). An `Action` is clicked and lives on the `Buildings` layer, which only has tiles on
walls and fixtures: `SetProperties` needs a tile that exists there (or `SetTilesheet` + `SetIndex` to add one). A
`TouchAction` fires when the player steps on the tile and lives on the `Back` layer, which has a tile wherever the
player can walk:

```json
{
  "Action": "EditMap",
  "Target": "Maps/FarmHouse",
  "MapTiles": [
    {
      "Position": { "X": 5, "Y": 5 },
      "Layer": "Back",
      "SetProperties": { "TouchAction": "6135.UIFramework_OpenMenu {{ModId}}/demo" }
    }
  ]
}
```

## Collections

**Sources.** `List`, `DataGrid`, `Repeat` and a dropdown's `ChoicesSource` take their rows from a source. Sources are
read when the UI opens, on `_Refresh` / `_Rebuild` and when what they read changes, never every frame:

| Source                                                         | Rows                                                                          |
|----------------------------------------------------------------|-------------------------------------------------------------------------------|
| `{ "Rows": [ { "name": "Parsnip", "price": 35 }, ... ] }` (or the array alone) | Inline rows: objects (`row.name`) or plain values (`row`)       |
| `"range:1..10"`, `"range:10..0..2"`, `{ "From": 1, "To": "${menu.max}", "Step": 1 }` | Numbers                                                 |
| `"query:ALL_ITEMS (O)"`, `{ "Query": "FLAVORED_ITEM Wine (O)398", "PerItemCondition": "..." }` | Vanilla item queries; rows have `id qualifiedId name displayName description price category quality stack type` and `item` (the item itself) |
| `"menu.items"`, `{ "State": "config.favorites" }`              | A state value holding a JSON array (`SetState` can replace it)                |
| `"${season.crops}"`, `{ "Value": "expr" }`                     | The list an expression gives (e.g. an outer row's field in a nested `Repeat`) |
| `"themes"`                                                     | The installed themes (`id name active`)                                       |
| `"asset:Data/Monsters"`                                        | A `Dictionary<string, string>` asset (`key value fields`, fields split on `/`) |
| `"fruits"` / `{ "Name": "fruits" }`                            | An entry of the menu's (or HUD's) `"Sources": { "fruits": ... }`, shared by several collections |
| `"hook:ModId/name"` (`"hook:name"` for the owner's own)        | Rows computed in C# (`DefineDataSource` / `ExposeRows`)                        |

A source object also takes `Filter` (an expression over the row), `Sort` (the row's sort key: numbers numerically,
text alphabetically), `SortDescending` and `Limit`. Inside a collection the row is `row`, `index` is its position,
and `"As": "fruit"` adds the name `fruit` (plus `fruitIndex`); nested collections reach outer rows by their names.
Item values expose members too (`row.item.displayName`).

- **`Repeat`** (`{ "Repeat": "menu.items", "As": "it", "Horizontal": true, "Children": [ ... ] }`) builds its
  children once per row, non-virtualized (ids `<repeat>.<n>.<child>`); use it for short lists and nested layouts. It is
  a stack, so `Horizontal`, `Spacing` and `Wrap` apply (a horizontal `Repeat` with `Wrap` flows into a grid of tiles).
- **`List`** is virtualized: `Source`, `RowTemplate` (the elements of one row), `RowHeight`, `VisibleRows`,
  `Selectable`, `BindSelected` (a state value holding the selected index, two-way), `OnValueChanged` (`event.index`,
  `event.row`) and `OnScroll`. Row elements are built under the row container's id (`list.row3.name`), never the
  item index, so fast scrolling never collides ids.
- **`DataGrid`** has every `IUIDataGrid` member: `Columns` (`Id`, `Header`, `Width`, `MinWidth`, `Align`, `Sortable`,
  `Resizable`, `Text` (default `${row.<Id>}`), `SortKey` / `SortNumber` expressions, a `Cell` element template and a
  `Tooltip`), `Sort` (`"profit desc"`) / `SortDescending`, `Filter` (an expression over the row; indices stay stable
  and it is re-checked when state changes), `Selectable`, `MultiSelect`, `BindSelected` / `BindSelection`
  (comma-separated indices), `RowTooltip`, `OnRowClick` / `OnRowActivated` / `OnValueChanged` (with `event.row` /
  `event.index`, and `row.*` in scope), `OnColumnResized` (`event.column`, `event.width`), `OnScroll` and
  `ScrollSound` / `SelectSound` / `SortSound`. A `Grid`'s `Columns` stays a track string.
- **Dropdowns** take `"ChoicesSource": "themes"` instead of `Choices`, with optional `ChoiceValue` / `ChoiceLabel`
  expressions (defaults: `row.value` / `id` / `key`, `row.label` / `displayName` / `name`).
- **`ItemImage`**'s `Item` accepts an item query (`"FLAVORED_ITEM Wine (O)398"`, tinted like the real item) or an
  expression giving an item (`"${row.item}"`); created items are cached by text.

## Rich tooltips and forms

**Rich tooltips.** Any element takes `"RichTooltip": { "MaxWidth": 400, "Blocks": [ ... ] }` (or the block array
alone), and a DataGrid takes the same as `RowTooltip` with `row.*` in scope. Blocks: `{ "Type": "Title" | "Line",
"Text", "Color" }` (the color may be an expression: `"${row.profit < 0 ? 'red' : 'green'}"`), `{ "Type": "Icon",
"Sprite": "sprite:...", "Source", "Scale" }`, `{ "Type": "Item", "Item": "(O)24" | "FLAVORED_ITEM ..." | "${row.item}" }`,
`{ "Type": "Divider" }` and `{ "Type": "Money", "Amount": "${row.price}" }`. Every block takes `"When": "expr"` and is
only shown while it holds.

**Named tooltips.** An owner's `Owners` entry can hold `"Tooltips": { "crop": { "MaxWidth": 420, "Blocks": [...] } }`,
and any `RichTooltip` / `RowTooltip` of that owner uses one with `{ "From": "crop" }` (its own blocks, if any, follow;
its own `MaxWidth` wins). Values still evaluate in the scope that shows the tooltip, so two grids can share one
row tooltip. Tooltips are also inherited: an image or label inside a row shows the row's tooltip, so cells do not
need their own copy.

**Live images.** An `Image`'s `Sprite` is a value like any other field: a literal reference, or a
`${...}` that gives a reference string, a `Texture2D` or a `Tuple<Texture2D, Rectangle>` (the usual game sprite
pair), so a row template can show a different sprite per row (`"Sprite": "${row.Crop.Sprite}"`). A C# row's
`Rectangle` / `Color` values work the same way in `Source` / `Tint`.

**Forms.** `{ "Type": "Form", "Fields": [ ... ], "ShowButtons": true, "OnSaved": [...], "OnCancelled": [...],
"OnChanged": [...] }` is an auto-form over state: each field is `{ "Id", "Bind": "config.volume", "Kind": "Checkbox" |
"Number" | "Integer" | "Text" | "Dropdown", "Label", "Tooltip", "Section", "Value" (default), "Min", "Max",
"Choices", "ReadOnly", "Validate" }` (`Kind` is one of those five; an `Integer` field's range defaults to the whole
`int` range, a `Number` field's to -999,999..999,999). Edits write the bound value right away; Cancel restores the
values of the last Save, and the form keeps an undo / redo history (`el[form].dirty`, `canUndo`, `canRedo`).
`"Model": "settings"` instead of `Fields` builds the form over a C# model, exactly like `AddForm`.

## Templates and composites

**Templates** are parameterized trees expanded where they are used (no registration, cheapest). A menu's
`Templates` holds its own; an owner's `Owners` entry holds `Templates` shared by all its UIs (the menu's win).

```jsonc
"Templates": {
  "section": {
    "Params": {
      "title": { "Type": "string", "Default": "Untitled" },      // string | number | bool | any
      "note":  { "Type": "string", "Required": true }             // missing → validation error
    },
    "Spacing": 6,                                                  // Horizontal / Spacing / Alignment of the body
    "Children": [
      { "Id": "head", "Type": "Stack", "Horizontal": true, "Children": [
          { "Id": "title", "Label": "${args.title}" },
          { "Id": "actions", "Outlet": "actions", "Horizontal": true } ] },     // a named outlet
      { "Id": "body", "Type": "Outlet", "Children": [ { "Label": "(empty)" } ] } // the default outlet + fallback content
    ]
  }
}
// an instance: "Type" (or "Template") names the template, the other fields are its arguments
{ "Id": "money", "Type": "section", "note": "Shown under the title", "Children": [
    { "Id": "reset", "Button": "Reset", "Outlet": "actions" },   // goes into the "actions" outlet
    { "Id": "field", "Label": "No Outlet → the default outlet" } ] }
```

- The body reads its arguments as `args.<name>` (defaults applied, converted to the parameter's `Type`). A state path
  argument (`"menu.amount"`) is a **reference**, `${...}` is live, anything else a literal. `"Bind": "args.value"`
  (and `SetState` / `AddState` / `ToggleState args.value ...`) write through a reference argument, so a template
  input edits the caller's state.
- Body ids are prefixed with the instance id (`money.title`); the instance's children keep their ids and the caller's
  scope. Inputs without `Bind` inside a body keep one value per instance. Children for an outlet the body does not
  declare are added at the end of the instance with a warning.
- A parameter's `Type` is `string`, `number`, `bool` or `any` (another name is warned about and the value is used as
  is). `ui_validate` reports missing `Required` arguments, unknown arguments and literals of the wrong type.

**Data composites** (`Composites`, keyed by global name `<ModId>.<Name>`) have the same `Params` / body / outlets,
plus `Expose`, `Commands` and `Publish`. They are registered next to C# composites, so data uses them as custom tags
(`{ "Type": "Pack.Id.MoneyField", "value": "menu.money" }`) or `"Type": "Composite"`, and C# uses them with
`AddComposite` (a two-way argument from C# is a getter under the name and its setter under `<name>.set`, or an
`IUISignal`). The owner is the longest loaded mod id the name starts with, or the entry's `Owner`. A changed entry
rebuilds every live instance in place.

```jsonc
"{{ModId}}.MoneyField": {
  "Params": { "label": { "Default": "Money:" }, "value": { "Type": "number", "Required": true } },
  "Horizontal": true,
  "Children": [
    { "Id": "caption", "Label": "${args.label}" },
    { "Id": "input", "Type": "NumberInput", "Bind": "args.value", "OnValueChanged": "6135.UIFramework_Publish changed" },
    { "Id": "after", "Outlet": "after" }
  ],
  "Expose": { "value": "args.value" },                          // el[id].value, IUIComposite.GetNumber("value")
  "Commands": { "reset": "6135.UIFramework_SetState args.value 0" }, // _Invoke #id.reset, IUIComposite.Invoke("reset")
  "Publish": [ "changed" ]                                      // the events the body raises; ui_validate checks instances' "On" against it
}
// instance side: "On" hears the composite's events (IUIComposite.Subscribe in C#)
{ "Id": "field", "Type": "{{ModId}}.MoneyField", "value": "menu.money", "On": { "changed": "..." } }
```

- **Dynamic includes.** `"Composite": "{{ModId}}.${menu.page}"` instantiates the new composite in place when the
  expression changes, so other mods can add pages to an extensible tabbed menu by defining composites of the right
  name.
- **C# composites** work the same way: `{ "Type": "Composite", "Composite": "ModId.Gauge", "Args": { ... } }` or the
  custom tag `{ "Type": "ModId.Gauge", "Value": "menu.volume" }` (every field other than the common element fields
  is an argument). The element's `Children` go into its `ContentTarget` (an id inside the composite; default the host
  of its first custom component, `<id>.host`).

## Contributions and decorations

A menu's **`Expose`** / **`Commands`** share values and commands with contributors, exactly like `Expose*` /
`ExposeCommand` in C#: `"Expose": { "money": "menu.money" }` (read as `ctx.money` in data, `GetNumber("money")` in
C#), `"Commands": { "bonus": [ ... ] }` (`_Invoke ctx.bonus`, `IUIScreenContext.Invoke("bonus")`).

**Contributions** (`Contributions`, keyed `<contributor>/<name>`) extend another mod's menu through the contributor's
own API instance, on C# and data menus alike:

```jsonc
"{{ModId}}/footer": {
  "Target": "6135.UIFrameworkExample/demo",   // <owner>/<menu>
  "Slot": "demo.footer", "Priority": 10,       // ContributeTo: rebuilt every time the menu opens
  "Children": [ { "Id": "log", "Button": "Log ${ctx.name}", "OnClick": "6135.UIFramework_Invoke ctx.log" } ],
  "On": { "ok": "6135.UIFramework_ShowToast Heard" },   // one subscription per contributor, menu and event
  "Decorate": [                                         // OnScreenBuilt: applied every time the menu opens
    { "Op": "Hide", "Target": "signals.divider" },
    { "Op": "InsertAfter", "Target": "close", "Children": [ { "Id": "mine", "Button": "Mine" } ] },
    { "Op": "Set", "Target": "about", "Fields": { "Tooltip": "Decorated for ${ctx.name}" } },
    { "Op": "Move", "Target": "mine", "Before": "ok" }
  ]
}
```

- Operations: `Hide`, `Show`, `Set` (`Visible Enabled Text Tooltip TooltipTitle Tag Width Height Margin
  HorizontalAlign VerticalAlign Color Font`, values may be live), `InsertBefore` / `InsertAfter` / `Append`
  (`Target` is the container) / `Replace` with `Children`, `Move` (`Before`, `After` or `Into`) and `Remove`. Every
  open first undoes the previous application, so edits never pile up; added elements belong to the contributor.
- An element inside a **sealed** subtree refuses every operation (logged as an error once); a menu's owner is never
  restricted.
- Expressions in a contribution read the owner's exposed values as `ctx.*`; `menu.*` is the contribution's own state.
  A contributor's entries for the same slot share one `ContributeTo` (in `Priority` order), and its `Decorate` / `On`
  for the same menu share one `OnScreenBuilt`, so C# code of the same mod should not register those for the same
  slot or menu. After `patch reload`, open target menus rebuild their slots and decorations at once.

## C# bridge and hybrid mods

C# mods can offer code to data by name, and keep their own UIs in JSON. Every hook is keyed `ModId/name`: any pack
may use it that way, and the owner's own data may write the short name.

| C# (`IStardewUIApi`)                               | Data                                                                                         |
|----------------------------------------------------|----------------------------------------------------------------------------------------------|
| `RegisterCommand("reset", call => ...)`            | `"OnClick": "@ModId/reset arg1 ${menu.x}"`, or `6135.UIFramework_Invoke ModId/reset ...`      |
| `RegisterFunction("t", args => ...)`               | `"${@ModId/t('key')}"` (text arguments; numeric / `true` / `false` results keep their type)  |
| `DefineDataSource("rows")` (`Count`, `Text`, `Number`, `Item`, `Refresh()`) | `"Source": "hook:ModId/rows"`, cells read `row.<field>`, `row.item`   |
| `ExposeRows("crops", () => list.ToArray())`        | `"Source": "hook:ModId/crops"`, cells read the objects' members (`row.Profit`, `row.Item`)     |
| `ExposeModel("settings", settings)`                | `model.settings.Day` (own data), `model[ModId/settings].Day`; `"Bind": "model.settings.Day"`; `{ "Type": "Form", "Model": "settings" }` |
| `ExposeModelSource("settings", () => settings.Value)` | The same, with the object resolved at every read (one per split-screen player over a `PerScreen<T>`) |
| `ExposeSignal("x", signal)`, `ExposeComputed(...)` | `@ModId/x` (read-only; data refreshes when it changes)                                        |
| `RegisterDrawHook("glow", (b, bounds, call) => ...)` | `"DrawExtra": "ModId/glow"` (after the element's content) or `"DrawOverlay": ...` (above the menu) |
| `DefineComposite("ModId.Gauge", ...)`              | A custom tag or `"Type": "Composite"` (see [Templates and composites](#templates-and-composites)) |
| `RunAction("...")`, `DataState("session.x")`       | Run any action / read and write data state from C#                                            |
| `ImportData(json)`, `ImportDataFile(path, watch)`  | Your JSON becomes the base layer of the data assets (Content Patcher packs can still patch it) |

- **Commands** get an `IUIDataCall`: `Args` (interpolated), `OwnerModId`, `Menu`, `Element`, `Row` (your object for
  `ExposeRows` rows, the item for item rows, a dictionary for JSON rows) and `RowIndex`, plus `Evaluate(expr)`,
  `GetState(key)` / `SetState(key, value)` in the caller's scope. Data re-evaluates after every command. Commands are
  public: any pack, mail or trigger action can run them (`6135.UIFramework_Invoke`) with any arguments, so validate
  `Args`, and act on the calling player's state (a command runs on the screen that raised it).
- **Functions** can be registered (or replaced) at any time; registering one invalidates every cached data value, so
  all data UIs re-read their values on the next tick (register again after a language change to refresh text).
- **Models** are read by public properties and fields (case-insensitive) with the same conversions as forms (integers
  round, enums by name). An object implementing `INotifyPropertyChanged` / `INotifyCollectionChanged` refreshes data
  when it notifies; other model reads are re-evaluated once per tick. Exposed rows are read again whenever data state
  moves (after a command, a state write, a signal change); `IUIDataSource.Refresh()` tells data a source changed.
- **Composite arguments** are data values that convert to whatever the C# builder asks for: text that is a state /
  model path (`menu.volume`, `config.x`, `model.settings.Day`, `@ModId/x`) is a **reference** (`GetNumberGetter`
  reads it, `GetNumberSetter` writes it), `${...}` is live, other values are literals, and `GetAction` runs an action
  list. Defining a composite or exposing a model later rebuilds the data UIs.
- **JSON for C# mods.** `ImportData(json)` / `ImportDataFile(path, watch)` take `{ "Menus": { "main": {...} },
  "Huds": {...}, "Sprites": {...}, "Owner": {...}, "Composites": {...}, "Contributions": {...} }`; keys without an
  owner get your mod id. With `watch: true` (for development) the file is watched and re-imported on save, and open
  menus rebuild in place: point it at your project's source folder (e.g. `#if DEBUG` a full path) to edit UIs without
  rebuilding. Content Patcher tokens do not apply in imported JSON; use a registered `t()` function or `loc()` for
  text.
- **Mixing C# with a data menu.** The menu's `IUIMenu` handle stays the same across rebuilds (`GetMenu`,
  `BindToggleHotkey` and the owner's `SetTooltipDelay` / `SetDefaultStyle` keep working), but its elements are
  rebuilt, so do not cache element handles: attach through hooks, slots or `OnScreenBuilt`, which runs again after
  every rebuild.

`[CP] UI Framework Example` has a hybrid menu over the example mod's `VolumeGauge` / `FrameBox` composites, its
`greet` command, `sparkle` draw hook and `settings` model (shown when `UIFrameworkExample` is installed), and Profit
Calculator keeps its main menu in `assets/ui.json`.

## Hot reload and tooling

- **Hot reload.** Editing an asset (`patch reload`, a Content Patcher condition changing at day start, a watched
  `ImportDataFile` save) re-reads the assets on the next tick. Entries are compared by content hash, so only changed
  ones rebuild, **in place**: an open menu stays open, child menus survive, and focus, scroll offsets, list / grid
  positions, sort, selection and column widths are kept. State lives outside the tree, so it is kept too.
- **Console.** `ui_data` (every data menu, HUD, composite and contribution with its status and message counts,
  sprites, C# hooks and imported data), `ui_validate [<owner/menu>]` (every message, path-qualified), `ui_reload`
  (re-read now), `ui_schema` (JSON Schemas for editors), `ui_state list|get|set|reset ...` (inspect and change state),
  `ui_open` / `ui_close`.
- **From C# to JSON.** The inspector's **J** key and `ui_export <owner> <menu> json` export any open menu, C# or
  data, as a `Menus` entry (`Mods/UIFramework/export/<owner>-<menu>.json`, log, clipboard). Values that were C#
  delegates are exported as their current value with a `TODO` note, so porting a C# screen starts from a working
  layout.

## Limitations

- Custom drawing, custom components and data computed in C# cannot be written in JSON; a C# mod has to register them
  (draw hooks, composites, sources, functions) for data to reference by name.
- Menu and element `Condition`s are game state queries checked when the menu opens and on `_Refresh`, not every
  frame; use `Visible` / `If` / `When` with an expression (optionally `gsq(...)`) for live conditions. `gsq()` is
  cached per tick, so random queries flicker.
- Content Patcher tokens only apply to entries patched into the assets, not to `From` files or imported JSON.
- `config.*` is global across saves (per owner); use `player.*` for per-save values. The Content Patcher token only
  updates at Content Patcher's update points.
- Elements without an `Id` cannot be targeted reliably by other packs' patches, decorations or `el[id]`.
- A C# menu, HUD or composite with the same key always wins over a data entry.
