# UI Framework: Examples

Two example mods show every [UI Framework](UI-Framework) feature in action. They're for mod authors; players don't
need them. Install both to see how C# and data work together.

| Example | Built with | Open it |
|---------|------------|---------|
| **UI Framework Example** (`UIFrameworkExample/`) | C# | **F9**, or `ui_demo` in the console |
| **[CP] UI Framework Example** (`[CP] UI Framework Example/`) | Content Patcher JSON only | **F10**, or `ui_open 6135.UIFrameworkExample.CP/demo` |

> **Note:** both examples use **F9**: the C# demo opens on it and the pack's HUD toggles on it. Use `ui_demo` or
> Ctrl+F10 (the pack's HUD hotkey) if you want only one of them.

## The C# example

`UIFrameworkExample/ModEntry.cs` builds its demo menu entirely through the C# API. It compiles against its own copy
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
| HUD | A draggable HUD widget (`ui_hud` toggles it). |

It also hands code to data UIs by name: `VolumeGauge` and `FrameBox` as C# composites, a `greet` command, a `sparkle`
draw hook and a `settings` model. The pack's **C# bridge** menu uses all of them.

## The content pack example

`[CP] UI Framework Example/content.json` is a complete pack with **no C#**. Every menu below is plain Content
Patcher data.

**Demo menu (F10)**, with tabs built from a `Switch`. It fits its content but sets `"Resizable": true`, so you can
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
| HUD (top left) | Your money and the demo's click count. It stays visible over menus (`ShowOverMenus`). Toggle it with **Toggle HUD**, F9 or Ctrl+F10. |
| Cross-mod | Templates with default parameters and named outlets, a data composite (`MoneyField`), a dynamic page, exposed values and commands, and a slot filled by a contribution. |
| C# bridge | Only when the C# example is installed: its gauge, frame, command, draw hook and model, used from data. |

The pack also contributes to the C# demo: it adds a line and a button to its footer slot, hides and adds elements
through decorations, and tries to hide a **sealed** element. That last attempt is refused on purpose and logged, to
show sealing works.

## Try it yourself

1. Open the pack's demo, then edit `content.json` in the pack's folder.
2. Run `patch reload 6135.UIFrameworkExample.CP`. The open menu rebuilds in place and keeps what you typed.
3. Run `ui_validate` to see any mistakes, with the exact path to each one.

The [Content Pack Guide](UI-Framework-Content-Pack-Guide) explains every field the pack uses.
