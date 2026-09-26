# UI Framework: Examples

Two example mods show most [UI Framework](UI-Framework) features in action. They're for mod authors; players don't
need them. Install both to see how C# and data work together. Both are optional files on the
[UI Framework Nexus page](https://www.nexusmods.com/stardewvalley/mods/52945).

| Example | Built with | Open it |
|---------|------------|---------|
| **UI Framework Example** (`UIFrameworkExample/`) | C# | **F9**, or `uiex_demo` in the console (once a save is loaded); **F7** or `uiex_items` for the item images screen |
| **[CP] UI Framework Example** (`[CP] UI Framework Example/`) | Content Patcher JSON only | **F6**, or `ui_open 6135.UIFrameworkExample.CP/demo` |

## The C# example

[`UIFrameworkExample/DemoMenu.cs`](https://github.com/6135/StardewValleyMods/blob/master/UIFrameworkExample/DemoMenu.cs) builds its demo menu entirely through the C# API. It compiles against its own copy
of `IStardewUIApi.cs` only, exactly like a third-party mod would.

| Part | Shows |
|------|-------|
| Form | A two-column grid with one of each input: text, number, dropdown, checkbox, slider. |
| Volume gauge | A custom-drawn component (`VolumeGauge.cs`, an `IUICustomComponent`). |
| Frame box | A hand-drawn frame around built-in checkboxes (`FrameBox.cs`, `AddCustom` with a build step). |
| Money field | A composite (`DefineComposite` / `AddComposite`), plus the pack's data composite used from C#. |
| Footer slot | An extension slot the pack contributes to, with exposed values and a `log` command. |
| Data grid | A sortable, filterable, resizable table with selection and row tooltips. |
| Rich text | `[b]`, `[color]` and `[link]` markup, and a rich tooltip on the OK button. |
| Signals | A summary label that updates from the day and season inputs. |
| Settings form | A Save / Cancel / Undo / Redo form generated from `DemoSettings.cs` (`AddForm`). |
| Theme row | A dropdown that switches the theme for every framework menu. |
| HUD | A draggable HUD widget (`uiex_hud` toggles it). |
| Item images (F7, `uiex_items`) | `ItemImageDemo.cs`: item images, overlays, the dropdown scroll indicator and `ItemInstance` tooltips. |

It also hands code to data UIs by name: `VolumeGauge` and `FrameBox` as C# composites, a `greet` command, a `sparkle`
draw hook and a `settings` model. The pack's **C# bridge** menu uses all of them.

## The content pack example

`[CP] UI Framework Example/content.json` is a complete pack with **no C#**. Every menu below is plain Content
Patcher data.

**Demo menu (F6)**, with tabs built from a `Switch`. It fits its content but sets `"Resizable": true`, so you can
resize it from the dotted grip in the bottom-right corner; its tab row and footer set `"Wrap": true`, so their
buttons move onto new lines as you make it narrower:

| Tab | Shows |
|-----|-------|
| Form | Inputs bound to `menu.*` state, and a live summary line (`${...}` expressions). |
| Buttons | A click counter (`AddState`), toasts, and **Get 100g**, a vanilla `AddMoney` trigger action. Hovering it shows a help line (an `Out` binding plus `If`). |
| Media & theme | Images from `sprite:`, `item:` and `asset:` references, a flavored wine (an item query), and a theme dropdown. |
| Collections | A nested `Repeat`, a `List` with a row template, and a sortable, filterable `DataGrid` with conditional row tooltips. |

**Other screens:**

| Screen | Shows |
|--------|-------|
| Settings | A data `Form` over `config.*` values, kept across saves. A Content Patcher patch reads them back through the `6135.UIFramework/State` token to edit the parsnip's description. |
| About | Rich text, opened as a child menu by a trigger action. |
| HUD (top left) | Your money and the demo's click count. It starts hidden; toggle it with **Toggle HUD** or Ctrl+H. It stays visible over menus (`ShowOverMenus`). |
| Cross-mod | Templates with default parameters and named outlets, a data composite (`MoneyField`), a dynamic page, exposed values and commands, and a slot filled by a contribution. |
| C# bridge | Only when the C# example is installed: its gauge, frame, command, draw hook and model, used from data. |

The pack also contributes to the C# demo: it adds a line and a button to its footer slot, hides and adds elements
through decorations. With the pack's `ShowSealedRefusal` config option on (default off), it also tries to hide a
**sealed** element; that attempt is refused on purpose and logged, to show sealing works.

## Try it yourself

1. Open the pack's demo, then edit `content.json` in the pack's folder.
2. Run `patch reload 6135.UIFrameworkExample.CP`. The open menu rebuilds in place and keeps what you typed.
3. Run `ui_validate` to see any mistakes, with the exact path to each one.

The [Content Pack Guide](UI-Framework-Content-Pack-Guide) explains every field the pack uses.
