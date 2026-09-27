# UI Framework: C# Guide

Every member mentioned here is listed in the [API Reference](UI-Framework-API-Reference).

There are two ways in. **Content pack authors** write screens as JSON data with Content Patcher and need no C# at all:
jump to [Data-driven UIs](UI-Framework-Content-Pack-Guide). **C# mods** use the builder API below, and can also keep their
screens in JSON and offer code to data by name ([C# bridge](UI-Framework-Content-Pack-Guide#c-bridge-and-hybrid-mods)).

## Getting started

1. Copy [`Api/Public/IStardewUIApi.cs`](https://github.com/6135/StardewValleyMods/blob/master/StardewUIFramework/Api/Public/IStardewUIApi.cs) into your project. It is the single file
   consumers need; you may change its namespace. Do **not** add a project or DLL reference to the framework.
2. Declare the dependency in your `manifest.json`:

   ```json
   "Dependencies": [ { "UniqueID": "6135.UIFramework", "MinimumVersion": "1.8.0", "IsRequired": true } ]
   ```

   Set `MinimumVersion` to the framework version you build against (see [Versioning](#versioning)).

3. Request the API once the game has launched:

   ```csharp
   private void OnGameLaunched(object? sender, GameLaunchedEventArgs e)
   {
       IStardewUIApi? ui = Helper.ModRegistry.GetApi<IStardewUIApi>("6135.UIFramework");
       if (ui == null)
       {
           Monitor.Log("UI Framework is not installed.", LogLevel.Warn);
           return;
       }
       // build menus here
   }
   ```

SMAPI generates a proxy (Pintail) that maps your copy of the interface onto the framework's object. Every mod gets
its own API instance, so the ids you pick for menus, elements and hotkeys are private to your mod.

## Minimal example

A menu with a label and a button, toggled with F9. `Root` is a vertical stack, so the two elements appear one above
the other. The label text is a delegate, so it updates on its own every frame.

```csharp
using StardewModdingAPI;
using StardewModdingAPI.Events;
using UIFramework.Api; // the namespace of your copy of IStardewUIApi.cs

public class ModEntry : Mod
{
    private IUIMenu? menu;
    private int clicks;

    public override void Entry(IModHelper helper)
    {
        helper.Events.GameLoop.GameLaunched += OnGameLaunched;
    }

    private void OnGameLaunched(object? sender, GameLaunchedEventArgs e)
    {
        IStardewUIApi? ui = Helper.ModRegistry.GetApi<IStardewUIApi>("6135.UIFramework");
        if (ui == null)
        {
            Monitor.Log("UI Framework (6135.UIFramework) is not installed.", LogLevel.Warn);
            return;
        }

        IUIMenuOptions options = ui.CreateMenuOptions();
        options.Title = () => "Hello from UI Framework";
        options.Width = 480;
        menu = ui.CreateMenu("hello", options);

        ui.AddLabel(menu.Root, "text", () => $"The button was clicked {clicks} times.");

        IUIButton button = ui.AddButton(menu.Root, "ok", () => "Click me", _ => clicks++);
        button.HorizontalAlign = UIAlign.Center;
        button.Tooltip = () => "Enter also triggers this button.";
        menu.DefaultButton = button;

        ui.BindToggleHotkey(menu, "F9");
    }
}
```

The [example mod](https://github.com/6135/StardewValleyMods/blob/master/UIFrameworkExample/DemoMenu.cs) (see [UI Framework Examples](UI-Framework-Examples#the-c-example)) goes further: a two-column form with one of
every input type, a virtualized list with selection, a custom-drawn component
([`VolumeGauge.cs`](https://github.com/6135/StardewValleyMods/blob/master/UIFrameworkExample/VolumeGauge.cs)), OK/Close buttons and a `uiex_demo` console command, plus
one demo per feature: a composite "money field" and a hand-drawn frame around built-in checkboxes
([`FrameBox.cs`](https://github.com/6135/StardewValleyMods/blob/master/UIFrameworkExample/FrameBox.cs)), an extension slot the mod contributes to itself, a sortable
data grid, a rich-text header and a rich tooltip, signals bound to the form inputs, a Save / Cancel / Undo / Redo
form generated from [`DemoSettings.cs`](https://github.com/6135/StardewValleyMods/blob/master/UIFrameworkExample/DemoSettings.cs), a draggable HUD widget (`uiex_hud`)
and a theme dropdown. It compiles against the copied API file only. The samples in the sections below are adapted
from it.

## Concepts

### Menus and the component tree

A screen is an `IUIMenu` created with `CreateMenu(id, options)`. Every menu owns a `Root` container (a vertical
`IUIStack` with 8 px spacing, stretched to the menu's content area) and you build a tree under it with the `Add*`
methods. Each `Add*` call takes the parent container and an id and returns a typed handle (`IUIButton`,
`IUIGrid`, ...) so you rarely need to look elements up by string; `menu.Find(id)` / `api.Find(menu, id)` exist for
convenience. Ids should be unique within a menu; a duplicate is logged at debug level and `Find` returns the first
match.

`CreateMenu` with an id that already exists replaces the old menu. `DestroyMenu(id)` closes and forgets it.

While open, the framework hosts the tree in a real `IClickableMenu` (`Game1.activeClickableMenu`, or a child menu
when you use `OpenAsChild`). Re-opening reuses the same tree, so keep state that has to survive a close/open cycle in
your own fields and expose it through delegates (see value binding below).

Menu chrome and placement come from `IUIMenuOptions` / the same properties on `IUIMenu`:

- `Title` (drawn on the vanilla scroll banner above the box), `DrawBox` (the vanilla dialogue box), `ShowCloseButton`.
- `Width` / `Height`: fixed size, or `null` to fit the content. The result is clamped to the UI viewport.
- `Anchor` (`Center` by default, or an edge / corner) or `Explicit` with `X` / `Y`; `SetPosition(x, y)` switches to
  `Explicit`. While a menu is open, a centered axis keeps the position of its first layout: content that grows or
  shrinks (a line shown on hover, a tab switch) extends the window from where it is instead of re-centering it under
  the cursor. It is centered again when it reopens, the game window is resized or its position properties change.
- `Modal` (default `true`). When it is `false`, a click outside the box closes the menu.
- `DimBackground` (default `true`) darkens the screen, unless the player turned on "Show menu background" in the
  game options (the game then draws its own backdrop).
- `Padding` between the box border and `Root`.
- `CloseOnEscape` (default `true`).

Lifecycle: `Open(force)` only opens when the player is free (`Context.IsPlayerFree`) unless `force` is `true`;
`OpenAsChild(parent)` needs an open parent framework menu; `Close()` fires `OnClose`. All framework menus are closed
when returning to the title screen or loading a save. `OnOpen`, `OnClose`, `OnUpdate` (every tick, with elapsed
milliseconds), `OnKey` and `OnScroll` are menu-level callbacks.

### Layout containers

Positions are never hard-coded. Every container measures its children and arranges them, and the whole tree is
re-laid out when the window is resized, when a size-affecting property changes, when the tree changes, or when you
call `InvalidateLayout()`. Every element can also report its minimum width, the narrowest it can be laid out at
without its content overflowing (wrapping text at its longest word, stretched and star-sized parts at what they
contain); the player's resize grip uses it, so a window never gets narrower than its content allows.
By default nothing loses text to make room: buttons, checkboxes, dropdowns and single-line labels report their whole
text as their minimum, so a window gets narrower only through text that wraps, rows with `Wrap` that flow onto new
lines, grids sharing their columns, and sliders / text inputs taking less room. Set `Shrink` on a button, checkbox,
dropdown or label to let it shorten its text with "..." instead. `MinWidth` / `MaxWidth` on any element bound its width
(a fixed `Width` wins over both; `MinWidth` wins over `MaxWidth`). If a window is physically narrower than its
content (a small screen), text still shrinks to 70 % and then ends in "..." rather than overflowing, and a long menu
title is cut off with "..." so its banner is never wider than the window.

| Container       | Created with                                                       | Behaviour                                                                                                                                                                                                       |
|-----------------|--------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `IUIStack`      | `AddStack(parent, id, horizontal, spacing)`                        | Row or column with `Spacing` between children; `Alignment` is the default cross-axis alignment. A row with `Wrap` starts a new line when the next child doesn't fit.                                                                                                                 |
| `IUIGrid`       | `AddGrid(parent, id, columns, rows)`                               | Rows and columns from track strings; children choose a cell with `Row`, `Column`, `RowSpan`, `ColumnSpan`. `ColumnSpacing` / `RowSpacing` add gaps. Auto columns get their content's natural width when there is room and wrap their text when there isn't; star columns share what is left and their content is measured at the final column width.                                                             |
| `IUIPanel`      | `AddPanel(parent, id, drawBox, padding)`                           | Optional 9-slice box plus padding; children overlap and fill the padded area.                                                                                                                                   |
| `IUICanvas`     | `AddCanvas(parent, id)`                                            | Pixel-exact escape hatch: children are placed at their own `X` / `Y`.                                                                                                                                           |
| `IUIScrollView` | `AddScrollView(parent, id, viewportHeight)`                        | Clips its content to `ViewportHeight` and scrolls it vertically with a scrollbar (arrows, draggable thumb) and the mouse wheel. `ScrollOffset`, `MaxScroll`, `ScrollStep`, `ScrollTo`, `ScrollBy`, `OnScroll`.   |
| `IUIList`       | `AddList(parent, id, rowHeight, visibleRows, itemCount, buildRow)` | Virtualized list: only `VisibleRows` rows exist as elements; `buildRow(index, container)` is called whenever a row scrolls to a new index. Optional selection (`Selectable`, `SelectedIndex`, `OnValueChanged`). |

Grid track strings are comma separated. Each track is `auto` (size to content), a pixel size (`120px` or `120`), or
a star weight (`*`, `2*`) that shares the remaining space:

```csharp
IUIGrid form = ui.AddGrid(menu.Root, "form", "auto,*,120px", "auto,auto,auto");
IUILabel label = ui.AddLabel(form, "day.label", () => "Day:");   // row 0, column 0 by default
IUINumberInput day = ui.AddNumberInput(form, "day", () => this.day, v => this.day = v, 1, 28, 1, true);
day.Column = 1;
```

Every element has sizing and placement properties that its parent honours: `Width` / `Height` (`null` = size to
content), `MarginLeft/Top/Right/Bottom` (or `SetMargin(...)`), `HorizontalAlign` / `VerticalAlign` (`Start`, `Center`,
`End`, `Stretch`), `X` / `Y` for canvases and `Row` / `Column` / `RowSpan` / `ColumnSpan` for grids. `Bounds` gives
the absolute rectangle in UI pixels once layout has run. Elements can be moved between containers with
`IUIContainer.Add(child)` (it is detached from its previous parent) and removed with `Remove` / `Clear` /
`api.Remove(element)`.

All coordinates are UI pixels, the space `IClickableMenu` already works in (after the game's UI scale).

### Value binding

Value components take a `Func<T>` getter and an `Action<T>` setter, the same pattern Generic Mod Config Menu uses:

```csharp
ui.AddCheckbox(form, "seeds", () => config.PayForSeeds, v => config.PayForSeeds = v);
ui.AddTextInput(form, "name", () => name, v => name = v);
ui.AddNumberInput(form, "day", () => day, v => day = v, min: 1, max: 28, step: 1, clamp: true);
ui.AddSlider(form, "volume", () => volume, v => volume = v, 0, 100);
ui.AddDropdown(form, "season",
    () => new[] { "spring", "summer", "fall", "winter" },   // values
    () => new[] { "Spring", "Summer", "Fall", "Winter" },   // labels (null = use the values)
    () => season, v => season = v);
```

The getter is called every frame, so a value changed elsewhere shows up immediately; the setter runs when the player
changes the value. Text (`Func<string>`) works the same way for labels, buttons, titles, placeholders and tooltips,
which is what makes `helper.Translation.Get(...)` and live counters work with no extra code. Each value component also
exposes its current value as a plain property (`Value`, `SelectedIndex`, `SelectedValue`) and raises
`OnValueChanged` with an `IUIValueEvent` carrying the old and new value (`OldValue`/`NewValue` as strings,
`OldNumber`/`NewNumber`, `OldBool`/`NewBool`, `OldIndex`/`NewIndex`; only the pair matching the element's type is
meaningful).

`IUITextInput.Validate` (`Func<string, bool>`) and `IUINumberInput.Validate` (`Func<double, bool>`) run with the
prospective value before the setter; return `false` to reject the edit.

### Events and the `Handled` flag

Every element has delegate properties for its events: `OnClick`, `OnRightClick` (`Action<IUIClickEvent>`), `OnHover`,
`OnHoverEnd`, `OnFocus`, `OnBlur` (`Action<IUIElement>`), `OnKey` (`Func<IUIKeyEvent, bool>`), `OnDrawExtra` and
`OnDrawOverlay` (`Action<SpriteBatch, Rectangle>`). Value components add `OnValueChanged`, inputs add `OnSubmit`
(Enter), scrollable ones add `OnScroll`.

Routing of a click:

1. Overlay elements (an open dropdown list) get the event first. Clicking outside an open dropdown closes it *and*
   swallows the click.
2. The deepest visible, enabled element under the cursor is the target (scroll views only hit inside their
   viewport). A target you keep typing into or navigating (text and number inputs, data grids, custom components
   with `WantsFocus`) takes keyboard focus; clicking anything else clears focus. Click-once controls (buttons,
   checkboxes, dropdowns, sliders) do their job on the click and do not keep focus, so they are not left
   highlighted and one Escape still closes the menu. Tab and arrows still move focus onto them, and the gamepad
   cursor snaps to them.
3. The event is delivered to the target, then bubbles to each ancestor until someone sets `IUIEvent.Handled = true`
   (buttons, checkboxes, dropdowns and custom components that return `true` from `OnClick` mark their own clicks
   handled). This lets a list row react to clicks on any of its children.

Key presses go to the focused element and bubble the same way (`OnKey` returns `true` to mark handled), then to the
menu's `OnKey`, then to the built-in bindings described below. A left-click drag (`leftClickHeld` / `releaseLeftClick`)
stays captured by the element that received the click, which is how scrollbar thumbs and sliders drag.

`OnDrawExtra` runs right after the element drew itself, with its absolute bounds, for decorations. `OnDrawOverlay`
runs in the overlay pass on top of the whole menu, which is enough for a hover box without writing a custom component.

Every consumer callback is invoked inside a `try/catch`. An exception is logged with your mod id, element id and
event name, and that callback is then muted for that element so it cannot spam the log or crash the game loop.

### Overlay, dropdowns and popups

The menu draws in two passes: the tree in order, then an overlay pass for anything that has to sit above its
siblings (an open dropdown list, `OnDrawOverlay` callbacks, custom components with `WantsOverlay`). Overlay elements
also get first pick at input. Only one dropdown is open at a time; opening another closes the first. Dropdowns show
`MaxVisible` rows and scroll beyond that; the open list is clamped to the screen. When there are more choices than
`MaxVisible`, the open list shows a compact scroll indicator on its right edge: up / down arrows, dimmed at
either end, and a thumb sized to the visible share of the list. Clicking an arrow scrolls one row and clicking the
track jumps there. Tooltips are suppressed while a
popup is open. A list opened with the mouse holds keyboard focus only while it is open and gives it back when it
closes, so one Escape still closes the menu afterwards. A dropdown's own `OnKey` runs before its built-in arrow /
Enter handling, and while closed it picks up a choices delegate that returns a different array (the selected value
is kept when it still exists).

### Focus, keyboard and gamepad navigation

Buttons, checkboxes, dropdowns, text and number inputs, sliders and custom components with `WantsFocus` are
focusable. The framework owns `Game1.keyboardDispatcher.Subscriber` while a text or number input is focused and
restores the previous subscriber afterwards, so it does not fight other mods for text input.

Built-in keys (after element and menu `OnKey` handlers declined them):

- **Tab / Shift+Tab** cycle focus in layout order; **arrow keys** move to the nearest focusable element in that
  direction, except that Up/Down step a focused number input and Left/Right nudge a focused slider. Text inputs
  keep the caret at the end of the text (vanilla text box behaviour), so arrows still move focus while typing.
- **Enter** activates the focused element (button, checkbox, dropdown) or raises `OnSubmit` on an input; otherwise
  it clicks `IUIMenu.DefaultButton`. **Space** activates buttons, checkboxes and dropdowns. A custom component sees
  Enter in its `OnKey` first.
- **Escape** closes an open popup, else clears focus, else clicks `IUIMenu.CancelButton`, else closes the menu when
  `CloseOnEscape` is set, with the vanilla close sound. The game's menu key (`E` by default, gamepad **B**) does the
  same, except that a text field taking input keeps `E` as a letter.
- **Mouse wheel** scrolls the hovered scroll view, list, open dropdown or number input, then falls through to the
  menu's `OnScroll` (positive = up).

With a gamepad, framework menus work like vanilla menus (the game's snappy menus, on by default for controllers):

- The cursor snaps to the first control when a menu opens, and the d-pad / left stick move it to the nearest control
  in that direction; a scroll view scrolls to follow it. **A** clicks the control under the cursor, the right stick
  scrolls.
- In a data grid the cursor moves row by row (showing each row's tooltip), and the grid scrolls when it passes the
  first or last visible row.
- Left / right step a slider or number input under the cursor.
- **A** on a text or number input opens the game's on-screen keyboard (the Steam keyboard on a Steam Deck), which types
  into the input; closing it ends the edit.
- While a dropdown list is open, the d-pad moves through its choices and **A** picks the one under the cursor.
- **B** backs out like Escape: it closes an open list, then leaves a focused field, then closes the menu.

### Tooltips

Set `Tooltip` (`Func<string>`) on any element; `TooltipTitle` adds a bold title. The tooltip appears after the
delay from the framework config, or after the value you pass to `SetTooltipDelay(ms)` for your own menus (a negative
value goes back to the config default). It is drawn with the vanilla `IClickableMenu.drawHoverText`. For tooltips
with icons, item rows, money or colored lines, set `RichTooltip` instead (see
[Rich text and rich tooltips](#rich-text-and-rich-tooltips)).

Tooltips are inherited: an element without one shows its nearest ancestor's, so an image or label inside a
data grid row shows the row's tooltip, and a tooltip on a stack covers everything in it. Moving the cursor between
elements that share a tooltip does not restart the delay.

### Styles

`CreateStyle()` returns an `IUIStyle` whose members are all optional (`null` = inherit): `Font`, `TextColor`,
`HoverColor`, `BoxTexture` + `BoxSource` + `BoxScale` (the 9-slice used by panels and buttons), `Padding`,
`TextShadow`, `ClickSound`, `HoverSound`. Assign a style to `IUIElement.Style` for one element, or call
`SetDefaultStyle(style)` to apply it to every element your mod creates. Resolution order is theme default, then your
default style, then the element's own style.

Theme defaults are the vanilla look: `Game1.smallFont`, `Game1.textColor`, `Color.Wheat` hover tint, no text shadow,
button click `select`, checkbox `drumkit6`, dropdown open `shwip` / close `drumkit6`, scrolling `shiny4`, typing
`cowboy_monsterhit`, backspace `tinyWhip`, and no hover sound. Buttons and checkboxes also expose `ClickSound` /
`HoverSound` directly; an empty string is silent, `null` means theme default.

The player's active theme (see [Themes](UI-Framework#themes)) replaces those defaults for every mod; your styles still override
it. `ListThemes()`, `ActiveTheme` and `SetTheme(name)` let a mod offer the theme choice in its own screen, and
`ThemeColor("text" | "disabled-text" | "hover" | "scrollbar" | "border")` returns the active colors so custom
components can match. `ReducedMotion` tells custom components to skip animation.

### Custom components

Implement `IUICustomComponent` in your mod and attach it with `AddCustom(parent, id, implementation)`. The framework
wraps it so it takes part in layout, hit-testing, focus, hover, tooltips and event bubbling like a built-in element;
you only measure, draw and react:

| Member                                            | Description                                                                                 |
|---------------------------------------------------|---------------------------------------------------------------------------------------------|
| `Vector2 Measure(Vector2 available)`              | Return the desired size given the available size.                                           |
| `float MinimumWidth`                              | The narrowest width you can be drawn at without overflowing (return the desired width if you cannot shrink). Must not change state. |
| `void Draw(SpriteBatch b, Rectangle bounds)`      | Draw with the absolute bounds already resolved (in the overlay pass when `WantsOverlay`).   |
| `void Update(Rectangle bounds, double elapsedMs)` | Called every tick.                                                                          |
| `bool OnClick(int x, int y, bool rightButton)`    | Return `true` if the click was handled (stops bubbling).                                    |
| `void OnHover(int x, int y, bool entered)`        | Cursor entered (`entered` = `true`), moved inside (`true`), or left (`false`).              |
| `bool OnKey(Keys key, bool shift, bool ctrl)`     | Key pressed while focused. Return `true` if handled.                                        |
| `bool WantsFocus`                                 | Whether clicking gives this component keyboard focus.                                       |
| `bool WantsOverlay`                               | Draw in the overlay pass (on top of the whole menu) instead of in tree order; hit-tested before the tree. |

Every call into your implementation crosses the API proxy and is guarded like any other callback. The returned
`IUIElement` handle supports all the common properties (`Tooltip`, margins, alignment, `Visible`, `Enabled`, grid
cell, `OnDrawExtra`, ...). See `UIFrameworkExample/VolumeGauge.cs` for a complete component.

A custom component can also wrap built-in elements: the `AddCustom(parent, id, implementation, build)` overload is
described under [Composites](#composites).

### Hotkeys

`RegisterHotkey(id, keybindList, onPressed)` runs a delegate when a SMAPI keybind list is pressed;
`UnregisterHotkey(id)` removes it. `BindToggleHotkey(menu, keybindList)` opens or closes a menu with one key; pass an
empty string to unbind. Keybind lists use SMAPI's `KeybindList` string syntax, so you can feed values straight from
your Generic Mod Config Menu settings: `"F9"`, `"LeftControl + F8"`, `"LeftControl + F8, LeftShift + F9"`. An invalid
string is logged as a warning and removes the binding registered under that id. Hotkeys do not fire while the player
is typing (chat, a vanilla text box or a framework text input). A toggle hotkey looks its menu up when the key is
pressed and is dropped when that menu is destroyed or replaced (`DestroyMenu`, or `CreateMenu` with the same id), so
bind it again after re-creating a menu.

### Extension slots and screen context

A slot lets *other* mods add elements to one of your menus without touching the rest of it. The owner declares a
slot with `AddSlot(parent, id)`: an `IUISlot` is a stack-like container that the framework empties and rebuilds from
the registered contributions every time the menu opens, before layout. Slot ids are unique per menu and other mods
address the slot as (your mod id, menu id, slot id). The slot manages its own `Visible`: it is shown while it has
contributions and its `VisiblePredicate` (if any) returns true. The owner sets layout hints and limits on it:
`Horizontal` (row instead of column), `MaxHeight`, `MaxContributions` (0 = unlimited) and `VetoedContributors` (mod
ids to skip).

What contributors can see of the owner's menu is only what the owner shares through the `Expose*` members:
`Expose(menu, key, Func<string>)`, `ExposeNumber`, `ExposeBool` (values, read live), `ExposeCommand(menu, key,
Action)` (commands) and `Publish(menu, eventName)` (an event bus). Calling one of them again replaces the entry;
`null` removes it.

```csharp
// owner (mod id "6135.UIFrameworkExample", menu "demo")
IUISlot footer = ui.AddSlot(menu.Root, "demo.footer");
footer.Horizontal = true;
footer.MaxContributions = 4;
ui.Expose(menu, "name", () => name);
ui.ExposeNumber(menu, "volume", () => volume);
ui.ExposeCommand(menu, "log", () => Monitor.Log($"name={name} volume={volume}", LogLevel.Info));
menu.OnOpen = _ => ui.Publish(menu, "opened");
```

A contributor registers a build callback with `ContributeTo(ownerModId, menuId, slotId, build)` (or the overload
with a `priority`; contributions are ordered by ascending priority, then by mod id). `build` runs every time the
owning menu opens: it receives a container of its own inside the slot (id `"<slotId>.<yourModId>"`) to add elements
to through *your* API instance, and the owner's `IUIScreenContext`:

```csharp
// contributor (any mod, including the owner itself)
ui.ContributeTo("6135.UIFrameworkExample", "demo", "demo.footer", (slot, ctx) =>
{
    IUILabel info = ui.AddLabel(slot, "footer.info",
        () => $"Contributed: name={ctx.GetString("name")} volume={ctx.GetNumber("volume"):0}");
    info.VerticalAlign = UIAlign.Center;
    ui.AddButton(slot, "footer.log", () => "Log", _ => ctx.Invoke("log"));
    ctx.Subscribe("opened", () => Monitor.Log($"{ctx.OwnerModId}/{ctx.MenuId} opened", LogLevel.Trace));
});

foreach (IUISlotInfo slot in ui.ListSlots("6135.UIFrameworkExample"))
{
    Monitor.Log($"{slot.MenuId}/{slot.SlotId} ({(slot.Horizontal ? "row" : "column")})", LogLevel.Debug);
}
```

`IUIScreenContext` reads values with `GetString` / `GetNumber` / `GetBool` (conversions between the three kinds are
automatic; unknown keys give `""` / `0` / `false`), lists them with `Keys` / `HasValue`, runs commands with
`Invoke` / `HasCommand` (a faulting command is logged against the owner and muted) and listens with `Subscribe` /
`Unsubscribe`. One contribution per (mod, slot): calling `ContributeTo` again replaces it, `RemoveContribution`
removes it the next time the menu opens, and the registration is kept even if the owner's menu does not exist yet.
`ListSlots(ownerModId)` returns every slot declared by that mod's menus with their hints, so a contributor can adapt
at runtime; `ui_slots` prints the slot map of every open menu.

`OnScreenBuilt(ownerModId, menuId, decorate)` goes further than a slot: `decorate` runs every time the menu opens,
after all slot contributions and before layout, with the owner's `IUIMenu`, so it sees the final tree and can hide
an element, change a tooltip or add a button next to an existing one through `IUIMenu.Find`. Registering makes your
API instance a *decorator* of that menu, allowed to add elements outside sealed subtrees. One decorator per (mod,
menu); calling again replaces it, `null` removes it.

Owners opt an element and its descendants out of all of this with `IUIElement.Sealed = true`. The framework cannot
attribute a property setter to a caller, so sealing is enforced on lookup and tree edits instead: `IUIMenu.Find`
while a slot contribution or `OnScreenBuilt` decorator of another mod is running, and `IStardewUIApi.Find` from
another mod's API instance, return `null` for a sealed element and everything below it; `IStardewUIApi.Remove` of,
and any `Add*` into, a sealed subtree from another mod's API instance throw `InvalidOperationException`. A slot
contributor keeps full access to the container it was handed, even under a sealed ancestor. The owner of the menu is
never restricted. Contribution and decorator callbacks run under the guard of the mod that registered them: one that
throws is logged and muted.

### Composites

A composite is a subtree packaged under a global name so that *any* mod can instantiate it without sharing an
assembly; the framework is the only DLL anyone references. Define it once with `DefineComposite(name, build)`
(prefix the name with your mod id: `"<ModId>.<Name>"`; defining one of your own names again replaces it, a name
another mod defined is refused with a warning, `UndefineComposite` removes one of yours,
`HasComposite` / `ListComposites` query the registry, `ui_composites` prints it). The builder receives an
`IUICompositeHost` (the container it fills, laid out as a column) and an `IUICompositeArgs` bag:

```csharp
private const string MoneyFieldName = "6135.UIFrameworkExample.MoneyField";

ui.DefineComposite(MoneyFieldName, (host, args) =>
{
    Func<double> get = args.GetNumberGetter("get") ?? (() => 0);
    Action<double> set = args.GetNumberSetter("set") ?? (_ => { });
    double max = args.Has("max") ? args.GetNumber("max") : 1000;

    IUIStack row = ui.AddStack(host, host.Id + ".row", true, 8);
    row.Alignment = UIAlign.Center;
    ui.AddLabel(row, host.Id + ".caption", () => args.GetString("label"));
    IUINumberInput input = ui.AddNumberInput(row, host.Id + ".input", get, set, 0, max, 10, true);
    input.Width = 160;
    input.OnValueChanged = _ => host.Publish("changed");
    ui.AddLabel(row, host.Id + ".suffix", () => "g");

    host.ExposeNumber("value", get);
    host.ExposeCommand("reset", () => set(0));
});
```

`IUICompositeArgs` (from `CreateCompositeArgs()`) is a string-keyed bag of proxy-safe values: `SetString` /
`SetNumber` / `SetBool`, `SetAction`, `SetGetter` / `SetSetter` (`Func<string>` / `Action<string>`),
`SetNumberGetter` / `SetNumberSetter`, plus `SetObject` for anything else (it crosses the API unproxied, so only share
types both mods know). The matching `Get*` return a default (`""`, `0`, `false`, `null`) when the key is missing or
holds another type; `Has(key)` and `Keys` inspect the bag.

Whoever uses the composite adds it like any element with `AddComposite(parent, id, name, args)` and gets an
`IUIComposite`: the same container the builder filled, plus the values (`GetValue` / `GetNumber` / `GetBool`),
commands (`Invoke` / `HasCommand`) and events (`Subscribe`) the builder exposed through the host. Edit `Args` and
call `Rebuild()` to apply new arguments. When no composite has that name yet the host stays empty (logged) until
`Rebuild()` is called after it was defined.

```csharp
IUICompositeArgs args = ui.CreateCompositeArgs();
args.SetString("label", "Money:");
args.SetNumberGetter("get", () => money);
args.SetNumberSetter("set", v => money = v);
args.SetNumber("max", 99999);
IUIComposite moneyField = ui.AddComposite(form, "money", MoneyFieldName, args);
moneyField.Row = 6;
moneyField.ColumnSpan = 2;
moneyField.Tooltip = () => $"Composite '{moneyField.CompositeName}': value = {moneyField.GetNumber("value"):0}";
moneyField.Subscribe("changed", () => Monitor.Log($"Money -> {money:0}g", LogLevel.Debug));
```

The builder runs under the defining mod's guard, and the defining mod's API instance may add children to the host
even though the menu belongs to another mod.

A custom component can embed built-in elements the same way. The `AddCustom(parent, id, implementation, build)`
overload calls `build` once with a container (`"<id>.host"`, a column) the component owns; the framework lays out,
draws, focuses and hit-tests those children like any others. The implementation draws first (its chrome), then the
host's children; the element measures as the larger of the two, or as the host alone when the implementation
returns `Vector2.Zero` from `Measure`. Its minimum width is likewise the larger of the implementation's
`MinimumWidth` and the host's (a pure frame like `FrameBox` returns 0):

```csharp
// FrameBox : IUICustomComponent draws a vanilla 9-slice frame and returns Vector2.Zero from Measure
IUIElement framed = ui.AddCustom(form, "options", new FrameBox(), host =>
{
    host.SetMargin(16);
    ui.AddCheckbox(host, "options.tips", () => showTips, v => showTips = v).Label = () => "Show tips";
    ui.AddCheckbox(host, "options.sounds", () => playSounds, v => playSounds = v).Label = () => "Play sounds";
});
framed.Row = 7;
framed.ColumnSpan = 2;
```

### Rich text and rich tooltips

Labels and buttons parse a small markup language when `RichText = true` (default `false`):

| Markup                                   | Effect                                                                                                    |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `[b]...[/b]`                             | Bold (drawn with `Utility.drawBoldText`).                                                                 |
| `[color=#RRGGBB]...[/color]`             | Colored span; `#RRGGBBAA` and `R,G,B[,A]` are accepted too.                                               |
| `[color=red]...[/color]`                 | Any XNA color name (`red`, `yellow`, `orange`, `Wheat`...; the same names data and theme color fields take), plus `grey`. |
| `[icon=(O)24]`                           | Inline sprite of a vanilla item, by qualified item id.                                                    |
| `[link=name]...[/link]`                  | Clickable span (blue, orange while hovered, underlined); labels raise `OnLink` with `name`.                |
| `[[` / `]]`                              | Literal `[` / `]`.                                                                                        |

Tags nest, are case-insensitive and unknown tags are drawn verbatim. Links are not clickable on buttons. Rich text
wraps like plain text (`Wrap`) and honours `Font`, `Scale`, `TextAlign` and the style / theme colors for unstyled
runs.

```csharp
IUILabel header = ui.AddLabel(menu.Root, "list.header",
    () => "[b]Items[/b] - [color=green]30[/color] rows, [link=help]help[/link]");
header.RichText = true;
header.OnLink = link => Monitor.Log($"Link clicked: {link}", LogLevel.Info);
```

A rich tooltip is built from blocks with the `CreateTooltip()` builder and assigned to `IUIElement.RichTooltip`;
when set it replaces `Tooltip` / `TooltipTitle` (`null` goes back to the plain tooltip). Every method returns the
builder so calls chain, line text supports the markup above, and delegates are evaluated each frame the tooltip is
visible. It is drawn in a vanilla box sized to its content after the usual tooltip delay.

| Builder method                                    | Block                                                                  |
|---------------------------------------------------|------------------------------------------------------------------------|
| `Title(Func<string>)`                             | Bold title in the dialogue font.                                       |
| `Line(Func<string>)`, `Line(Func<string>, Color)` | A line of rich text in the default text color, or in `color`.          |
| `Icon(Texture2D, Rectangle?, float)`              | A block icon on its own row.                                           |
| `Item(string qualifiedItemId)`                    | A vanilla item's sprite and display name on one row (e.g. `"(O)24"`).  |
| `Divider()`                                       | A horizontal rule.                                                     |
| `Money(Func<int>)`                                | A coin icon followed by the amount, like vanilla shop tooltips.        |
| `MaxWidth(int px)`                                | Wrap lines wider than this (0 = only the screen limits the width).     |
| `Clear()`                                         | Remove every block.                                                    |

```csharp
IUIElement ok = menu.Find("ok");
ok.RichTooltip = ui.CreateTooltip()
    .Title(() => "Submit")
    .Line(() => "Enter also triggers this button.")
    .Divider()
    .Item("(O)24")
    .Money(() => 35 * (clicks + 1))
    .Line(() => $"Clicked [b]{clicks}[/b] times", Color.DarkGreen)
    .MaxWidth(360);
```

### Data grid

`AddDataGrid(parent, id, rowHeight, visibleRows, rowCount)` adds an `IUIDataGrid`: a virtualized table with a header
row, sortable / resizable columns, filtering, row selection and keyboard navigation. Like `IUIList`, only the visible
rows exist as elements; `rowCount` is re-queried every tick and on `Refresh()`. Rows are always addressed by their
**underlying** index (0 .. rowCount - 1, as your data source knows them); sorting and filtering only change the
display order.

Columns are appended with `AddColumn(id, header, width)` (`width` uses the grid track syntax: `auto`, `120px`, `*`,
`2*`; star columns share the leftover width) and configured through the returned `IUIDataGridColumn`: `Text`
(`Func<int, string>`, the cell text for a row and the default sort key), `SortKey` (string) or `SortNumber` (numeric
sort), `Sortable` (clicking the header toggles ascending / descending), `Resizable` (drag the divider right of the
header; the width becomes pixels and `OnColumnResized` fires), `MinWidth`, `Align`, `BuildCell` (`Action<int,
IUIContainer>`, a custom renderer instead of a text label) and `CellTooltip`. `RemoveColumn`, `ColumnCount`,
`GetColumn` and `FindColumn` manage them afterwards.

```csharp
string[] names = { "Parsnip", "Cauliflower", "Potato", "Kale", "Melon", "Blueberry", "Pumpkin", "Cranberries" };
int count = 40;
IUIDataGrid grid = ui.AddDataGrid(menu.Root, "grid", 40, 5, () => count);
grid.Selectable = true;

IUIDataGridColumn item = grid.AddColumn("item", () => "Item", "*");
item.Text = row => $"{names[row % names.Length]} #{row + 1}";
item.Sortable = true;
item.Resizable = true;
item.MinWidth = 120;

IUIDataGridColumn price = grid.AddColumn("price", () => "Price", "140px");
price.Text = row => $"{(row * 37) % 500 + 25}g";
price.SortNumber = row => (row * 37) % 500 + 25;
price.Align = UIAlign.End;
price.Sortable = true;
price.CellTooltip = row => $"Row {row}: {names[row % names.Length]}";

grid.Filter = row => row % 2 == 0;      // underlying index; call grid.Refresh() when what it returns changes
grid.Sort("price", descending: true);   // or let the player click the header
grid.OnValueChanged = e => Monitor.Log($"Selected {e.NewIndex} (was {e.OldIndex})", LogLevel.Info);
grid.OnRowActivated = row => Monitor.Log($"Activated {row}", LogLevel.Info);
grid.OnRowClick = e =>
{
    if (e.Button == UIMouseButton.Right)
    {
        Monitor.Log($"Right-clicked row {e.Row} at {e.X},{e.Y}", LogLevel.Debug);
    }
};
```

Sorting: `Sort(columnId, descending)` / `ClearSort()` from code, `SortColumn` / `SortDescending` to read the state.
Filtering: `Filter` is a row predicate over underlying indices (`null` shows every row); `RowCount` is the number of
rows shown after filtering at the last refresh. `Refresh()` re-queries the row count, re-runs the filter and sort and
rebuilds the visible rows; the selection is kept by underlying index.

Selection (`Selectable`): a click selects a row; with `MultiSelect`, Ctrl-click toggles a row and Shift-click selects
a range. `SelectedRow` is the primary row (or -1) and `SelectedRows` every selected row in display order; setting
either replaces the selection without raising events, `ClearSelection()` empties it. Events: `OnValueChanged` when
the user changes the selection (`OldIndex` / `NewIndex` are underlying indices of the primary row), `OnRowClick`
for every left or right click on a row after selection was applied (an `IUIRowEvent`: a click event plus the
underlying `Row`), `OnRowActivated` on a double-click or Enter with a selected row, `RowTooltip` for a rich
tooltip per row, `OnScroll` after scrolling
(row delta). The grid is focusable: while focused, Up / Down / PageUp / PageDown / Home / End move the selection
(Shift extends it in multi-select) and Enter activates the primary row; the wheel scrolls one row per notch.
`ScrollToRow(row)` brings an underlying row into view (no-op when filtered out); `FirstVisibleIndex` is a display
position. `ScrollSound`, `SelectSound` and `SortSound` follow the usual rule (`null` = default, empty = silent).

### Signals and bindings

Signals are reactive values with automatic dependency tracking, for screens whose text or visibility depend on
several inputs without recomputing everything every frame. `Signal(initial)`, `SignalNumber(initial)` and
`SignalBool(initial)` create an `IUISignal`: one stored value exposed through three typed views (`Value`, `Number`,
`Flag`); the setter used last decides the kind and the other views convert from it (a number reads as its invariant
text and as `true` when non-zero, text reads as a number when it parses, a flag reads as `True` / `False` and
1 / 0). `Version` increments on every change and `Subscribe` / `Unsubscribe` run a handler after each change.

`Computed(Func<string>)`, `ComputedNumber(Func<double>)` and `ComputedBool(Func<bool>)` create an `IUIComputed`:
every signal (or computed) read while the delegate runs becomes a dependency, the value is lazy and cached, and it is
recomputed on the next read after a dependency changed. A dependency cycle is logged and the stale value kept.
`Subscribe` handlers run once per batch of changes, after the computed was invalidated.

Bindings connect them to elements: `BindText(label, computed)` / `BindTextToSignal(label, signal)` show the value in a
label that only re-flows when the version changes; `BindVisible(element, computed)` and `BindEnabled(element,
computed)` drive `Visible` / `Enabled` from the computed's `Flag`; `BindTextInput` / `BindNumberInput` / `BindCheckbox` / `BindSlider` / `BindDropdown(input, signal)` are two-way for text
inputs, number inputs, checkboxes, sliders and dropdowns (the input reads the signal instead of its getter and writes
it when edited; the setter it was created with is still called afterwards, so your own fields stay in sync).
`Unbind(element)` drops every
binding on an element and restores its original delegates; bindings are also dropped when the element leaves its
menu.

```csharp
IUISignal daySignal = ui.SignalNumber(day);
IUISignal seasonSignal = ui.Signal(season);
ui.BindNumberInput(dayInput, daySignal);            // an IUINumberInput created earlier
ui.BindDropdown(seasonDropdown, seasonSignal);   // an IUIDropdown created earlier

IUIComputed summary = ui.Computed(() => $"Day {daySignal.Number:0} of {seasonSignal.Value}");
IUILabel summaryLabel = ui.AddLabel(menu.Root, "signals.summary", () => string.Empty);
ui.BindText(summaryLabel, summary);
ui.BindVisible(summaryLabel, ui.ComputedBool(() => daySignal.Number > 0));
summary.Subscribe(() => Monitor.Log($"Summary changed (v{summary.Version}): {summary.Value}", LogLevel.Trace));
```

### Auto-forms

`AddForm(parent, id, model)` generates a complete settings form from a plain object: a two-column grid of caption /
input rows (with optional section headers and per-row validation messages) above a Save / Cancel / Undo / Redo
button row, returned as an `IUIForm`. The public read / write instance properties of `model` are used in declaration
order (base class first): `bool` becomes a checkbox, `int` / `uint` / `long` / `float` / `double` / `decimal` a number
input (integral types step by 1 with no decimals), `string` a text input (or a dropdown with a `Choices` attribute),
enums a dropdown of their names; other types are skipped with a debug log line. Captions come from the property
name split on camel case (`FarmName` becomes `Farm Name`).

Attributes are matched **by type name** (`Range` or `RangeAttribute`, and so on), so you can declare your own in your
mod or use the BCL ones from `System.ComponentModel` / `System.ComponentModel.DataAnnotations` without any shared
assembly:

| Attribute                  | Read from                                                                          | Effect                                                     |
|----------------------------|------------------------------------------------------------------------------------|------------------------------------------------------------|
| `Range(min, max)`          | `Minimum` / `Maximum` (or `Min` / `Max`) members; numbers or numeric strings.       | Number input range (otherwise the type's limits).          |
| `Choices(...)`             | A `string[] Values` property, else a `Csv` (or string `Values`) property.          | Turns a `string` property into a dropdown.                 |
| `Section(title)`           | `Title`, `Name` or `Text` (else the first string property).                        | A dialogue-font section title above the row.               |
| `Tooltip(text)`            | `Text`, `Tooltip` or `Description`; `Display(Description = ...)` also works.       | Tooltip on the generated input.                            |
| `DisplayName` / `Display`  | `DisplayName` or `Name`.                                                           | Caption instead of the split property name.                |
| `ReadOnly`                 | `IsReadOnly` when present (else read-only).                                        | The input is disabled.                                     |

A method named `Validate<Property>` on the model (public or not) runs before each write: it either takes the
prospective value as its single parameter, or takes no parameter and sees the value through the property (which is
restored afterwards). It returns `bool` (`false` rejects with the generic "Invalid value" message) or a `string`
(an error message; `null` / empty accepts). The message is shown under the row and the edit is rejected.

```csharp
public sealed class DemoSettings
{
    [Section("Farm")]
    public string FarmName { get; set; } = "Stardew";

    [Range(1, 28)]
    public int Day { get; set; } = 1;

    [Choices("spring,summer,fall,winter")]
    public string Season { get; set; } = "spring";

    public bool Pets { get; set; } = true;

    [Section("Game")]
    [Tooltip("How hard the farm is: Easy to VeryHard.")]
    public Difficulty Difficulty { get; set; } = Difficulty.Normal;

    public string? ValidateFarmName(string value) =>
        string.IsNullOrWhiteSpace(value) ? "The farm needs a name." : null;
}

IUIForm form = ui.AddForm(menu.Root, "settings", settings);
form.OnSaved = _ => Helper.WriteConfig(settings);
form.OnCancelled = _ => Monitor.Log("Settings cancelled.", LogLevel.Info);
form.OnChanged = f => Monitor.Log($"dirty={f.IsDirty} undo={f.CanUndo} redo={f.CanRedo}", LogLevel.Trace);
```

Edits write straight into the model; the form keeps a snapshot for `Cancel()` and an undo / redo history of every
committed change (`CanUndo` / `CanRedo` / `Undo()` / `Redo()`; Ctrl+Z and Ctrl+Y or Ctrl+Shift+Z while a field is
focused). `IsDirty` is true while any property differs from the last `Save()` (or the initial snapshot); `Save()`
clears the dirty state and the history and raises `OnSaved`; `Cancel()` restores the snapshot, refreshes the
controls and raises `OnCancelled`; `OnChanged` fires after every committed edit, undo, redo or cancel. Call
`Refresh()` after changing the model from code. `ShowButtons = false` hides the button row if you provide your own,
and `FieldFor(propertyName)` returns the generated input for a property so you can style it. The button captions
come from the framework's `i18n` (`form.save`, `form.cancel`, `form.undo`, `form.redo`, `form.invalid`).

### HUD widgets and toasts

`CreateHud(id)` returns an `IUIHud`: a tree of ordinary elements (build it under `hud.Root` with the same `Add*`
calls) drawn over the world from SMAPI's `Display.RenderedHud`, never as a menu. It hangs from a screen corner or
edge (`Anchor` plus the `X` / `Y` offsets), sizes to its content unless `Width` / `Height` are set, and draws a panel
box behind the content (`DrawBox`, `Opacity`). It hides itself while any menu is open, during events and while the
vanilla HUD is hidden, plus whenever `Visible` is false or `ShowWhen` returns false. With `Interactive = true` it
receives hover and clicks while no menu is open (the game only loses a click that an element handled) and the player
can drag it; the offset is saved with the game. HUD widgets never take keyboard focus, so text inputs in them are
display-only. `OnUpdate` runs once per game tick while shown (once in total, not once per split-screen player).

`ShowToast(text)`, `ShowToast(text, durationMs)` and `ShowToastWithIcon(text, icon, source, durationMs)` queue
notifications in the bottom-left corner: at most five are shown, each fades in and out over 200 ms and older ones
slide up when a newer one arrives. Toasts are drawn from `Display.RenderedHud` while no menu is open and from
`Display.RenderedActiveMenu` while one is, so they stay visible on top of menus.

### Player-owned layout

Windows are movable, collapsible and resizable by the player, and the result is saved per save file under the key
`"<yourModId>/<menuId>"`. This needs no code; set `PlayerLayout = false` on the menu or its options to opt out, and
call `ResetPlayerLayout(menu)` to drop the saved layout and restore the anchor / position / size you set.
Fixed-size windows (both `Width` and `Height` set) always get the resize grip. A window that fits its content only
gets it with `Resizable = true` (default `false`); once the player resizes it, it keeps that size and scrolls its
content, until `ResetPlayerLayout` (or `ui_layout_reset`) makes it fit its content again. A saved position is applied when the menu opens (before `OnOpen`), so values you set in `OnOpen`
override it. Interactive HUD widgets save their dragged anchor offset under `"hud:<yourModId>/<hudId>"` the same way.

### Split-screen

One `IUIMenu` serves every split-screen player: its tree, options and callbacks are shared, but it is open per
screen. `IsOpen`, `Open`, `Close`, `OpenMenu` / `CloseMenu` / `IsOpen(id)` and toggle hotkeys act on the player whose
screen is current, so each player opens and closes the menu on their own, and hover, focus, open popups and the
collapsed state are per player too. A HUD widget is shown or hidden per screen (a menu open, an event) and is hovered
and dragged per player; its `OnUpdate` runs once per game tick, not once per player.

Your delegates run on the screen that draws or raises them, so keep per-player data in a `PerScreen<T>` and read its
`.Value` there:

```csharp
private readonly PerScreen<CropSettings> settings = new(() => new CropSettings());
private readonly PerScreen<List<CropRow>> rows = new(() => new List<CropRow>());

ui.ExposeModelSource("settings", () => settings.Value);        // resolved at every read: each player's own object
ui.ExposeRows("rows", () => rows.Value.Cast<object>().ToArray()); // read on the screen that shows the rows
ui.RegisterCommand("recalc", call => rows.Value = Calculate(settings.Value)); // commands run on the calling screen
```

`ExposeModel(name, object)` shares one object between every player; use `ExposeModelSource` when each player needs
their own.

### Themes and accessibility

The player's theme (see [Themes](UI-Framework#themes)) is the bottom layer of every style resolution, so a mod gets it for free.
The theme asset is `Mods/6135.UIFramework/Themes` (a `Dictionary<string, ThemeData>` whose defaults come from
`assets/themes.json`; four themes ship: `default`, `dark`, `high-contrast`, `colorblind`) and Content Patcher packs
can add entries to it. A mod that wants to offer the choice in its own screen uses `ListThemes()`, `ActiveTheme` and
`SetTheme(name)` (which also saves the choice in the framework config); `ThemeColor(key)` returns the active
`text`, `disabled-text`, `hover`, `scrollbar` or `border` color (unknown keys return the text color) so custom
components match the theme:

```csharp
IUIStack row = ui.AddStack(menu.Root, "theme-row", true, 24);
ui.AddLabel(row, "theme.label", () => "Theme:");
IUIDropdown theme = ui.AddDropdown(row, "theme", ui.ListThemes, ui.ListThemes, () => ui.ActiveTheme, ui.SetTheme);
theme.AccessibleName = () => $"Theme dropdown: {ui.ActiveTheme}";
theme.OnValueChanged = e => ui.Announce($"Theme changed to {e.NewValue}");
```

Text scaling needs no code: the theme's `FontScale` times the player's `TextScale` is applied inside text
measurement and drawing, so labels, buttons, inputs and dropdowns grow together with their layout.

Screen reader support goes through [Stardew Access](https://www.nexusmods.com/stardewvalley/mods/16205) (mod id
`shoaib.stardewaccess`, 1.6.2+): when it is installed the framework speaks the menu title on open, the focused
element when focus moves, value changes on the focused element, selected list rows and the element under the cursor
once it rested there for the tooltip delay. The spoken text is `"<type>: <label / text / value>"` built from the
framework's `i18n` (`a11y.*` keys, e.g. "Button: OK", "Checkbox: Pay for seeds, checked", "Row 3 of 30"); set
`IUIElement.AccessibleName` (`Func<string>`) to replace it for one element, and call `Announce(text)` to speak your
own text (a no-op without a screen reader). `ReducedMotion` mirrors the player's config: the framework keeps the
text caret solid, and custom components should skip their own animations when it is `true`.

### Pseudo-localization

With `PseudoLocalize` on (config, GMCM or the `ui_pseudoloc` console command) every string that reaches the
framework's text path is accented, padded with `~` (30 % of its length) and bracketed: `Calculate` draws as
`[Çálçúláté~~~]`. Labels, buttons, checkbox labels, dropdown rows, placeholders, menu titles and plain tooltips are
transformed; text the player types, ids, link names and markup tags are not (rich text accents its text runs and
pads the whole document). Turn it on while developing to find labels that overflow their column or wrap badly
before a translation exists. Nothing in your code changes: the transformation happens at draw / measure time.

### Inspector and debug console

The inspector is a devtools-style overlay for framework menus. Toggle it with the `ui_inspect` console command or
the `InspectorHotkey` keybind (`F10` by default, configurable in GMCM); the hotkey only works while a framework menu
is open. The inspector is per split-screen player: one player inspecting leaves the other player's menus alone. While
it is on, the menu stops routing input and instead:

- every element's bounds are outlined (containers blue, leaves green, the inspected element orange with a
  translucent fill), margins are drawn as tinted bands and grid tracks as dotted lines;
- an info panel (placed away from the cursor) describes the element under the cursor: type and id, bounds and
  desired size, margins and explicit size, resolved alignment (`*` = parent default), grid cell or canvas position,
  style overrides, state (visible / enabled / focusable / focused) and the parent chain;
- keys edit the element live: **arrows** nudge `MarginLeft` / `MarginTop` (Shift x8), **+** / **-** change `Width`
  (Shift: `Height`; Ctrl x8; an element without an explicit size starts from its arranged size), **V** toggles
  `Visible`, **P** or a click pins the element so the panel stays on it while the cursor moves, **E** exports the
  menu as C#, **J** as JSON, **Esc** turns the inspector off. Layout-only containers (stacks, grids, spacers) can be inspected even though
  they are not hit-testable.

Export (**E** or `ui_export [<consumerId> <menuId>]`) writes the C# builder code that would recreate the menu
through the public API (`api.CreateMenu`, one `Add*` call per element with the right nesting and ids, an assignment
for every non-default property) to the SMAPI log, to `Mods/UIFramework/export/<consumerId>-<menuId>.cs` and to the
clipboard when the platform allows it. Delegates and textures cannot be serialized: the current value of text
delegates is exported as a lambda so the screen looks the same, and every such spot carries a `/* TODO */` marker.
Nudge a layout in-game, export it, paste the numbers back into your code. **J** (or `ui_export ... json`) exports
the menu as JSON instead, written to `Mods/UIFramework/export/<consumerId>-<menuId>.json` (log and clipboard as above).

The other console commands are diagnostics: `ui_list` (open menus with consumer, id, host type and element count),
`ui_dump [<consumerId> <menuId>]` (the element tree with bounds and state; the most recently opened menu without
arguments), `ui_find <text>` (elements of the open menus whose id contains the text), `ui_perf on|off|show`
(per-menu timing of the last 60 frames, off by default), `ui_slots` (slot map of every open menu with hints and
contributors), `ui_composites` (defined composite names), `ui_debug` (the simpler bounds-and-ids overlay) and
`ui_pseudoloc`. The `LogCallbacks` config flag traces every callback the framework invokes with your mod id,
element id and event name.

## Proxy rules

SMAPI maps your copy of the interfaces onto the framework's objects at runtime, which constrains what can cross the
API:

- Only **interfaces**, **enums**, **delegates**, primitives, `string` and types both sides already share
  (`Microsoft.Xna.Framework.*` such as `Vector2`, `Rectangle`, `Color`, `SpriteBatch`, `Texture2D`, `Keys`; SMAPI and
  game types) appear in the API. No framework class is ever visible to a consumer.
- Delegates (`Action`, `Action<T>`, `Func<T>`) are fine when every `T` is proxyable; event data is passed as
  interfaces (`IUIClickEvent`, `IUIValueEvent`, `IUIKeyEvent`).
- Interfaces you implement (`IUICustomComponent`) are proxied back into the framework.
- Cross-mod data (`IUIScreenContext`, `IUICompositeArgs`) is limited to strings, numbers, bools and delegates over
  them for the same reason; `IUICompositeArgs.SetObject` is the one escape hatch and crosses unproxied.
- Enums are matched by name; copy them verbatim.
- Objects you receive from the API (menus, elements, styles) must be handed back unchanged; the framework rejects
  objects it did not create ("was not created by this framework").
- The API has no optional parameters and no generics, so partial copies of the interface still line up.

## Versioning

Set `MinimumVersion` in your manifest to the framework version you build against (currently `1.8.0`), the version
your copy of `IStardewUIApi.cs` came with. `IStardewUIApi.ApiVersion` returns the installed framework's version (from
its manifest). Members are only ever **added**, never renamed or removed: additive changes bump the minor version,
and a breaking change would ship as a new `IStardewUIApi2` interface alongside the old one.
