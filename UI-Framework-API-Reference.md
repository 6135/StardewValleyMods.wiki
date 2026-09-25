# UI Framework: API Reference

Every type and member of `IStardewUIApi.cs`, the one file C# mods copy into their project (see [Getting started](UI-Framework-CSharp-Guide#getting-started)). New members are listed per version at the end of the [`IStardewUIApi`](#istardewuiapi) section.

Everything below is declared in [`Api/Public/IStardewUIApi.cs`](https://github.com/6135/StardewValleyMods/blob/master/StardewUIFramework/Api/Public/IStardewUIApi.cs). A browsable version
can be generated with Doxygen (see [Generating the API reference](Building-from-Source#generating-the-api-reference)).

## Enums

| Enum            | Values                                                                                                                             | Meaning                                                                                  |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| `UIAlign`       | `Start`, `Center`, `End`, `Stretch`                                                                                                | Alignment of an element inside the slot its parent gives it (or of text inside a label). |
| `UIFont`        | `Small`, `Dialogue`, `Tiny`                                                                                                        | Vanilla fonts: `Game1.smallFont`, `Game1.dialogueFont`, `Game1.tinyFont`.                |
| `UIAnchor`      | `Center`, `TopLeft`, `TopCenter`, `TopRight`, `MiddleLeft`, `MiddleRight`, `BottomLeft`, `BottomCenter`, `BottomRight`, `Explicit` | Where a menu is placed on screen; `Explicit` uses `IUIMenu.X` / `Y` verbatim.            |
| `UIMouseButton` | `Left`, `Right`                                                                                                                    | Mouse button of a click event.                                                           |
| `UIEventKind`   | `Click`, `RightClick`, `Hover`, `HoverEnd`, `ValueChanged`, `Focus`, `Blur`, `Key`, `Scroll`, `Open`, `Close`                      | Kind of a UI event (informational, mirrors the callback that raised it).                 |

## Event args

`IUIEvent` (base of every event):

| Member                  | Description                                                             |
|-------------------------|-------------------------------------------------------------------------|
| `UIEventKind Kind`      | What kind of event this is.                                             |
| `IUIElement Element`    | The element the event targets (`null` for menu-level events).           |
| `string ElementId`      | Id of `Element`, or an empty string.                                    |
| `bool Handled { set; }` | Set to `true` to stop the event bubbling to parent elements / the menu. |

`IUIClickEvent : IUIEvent`:

| Member                 | Description            |
|------------------------|------------------------|
| `int X`                | Cursor X in UI pixels. |
| `int Y`                | Cursor Y in UI pixels. |
| `UIMouseButton Button` | Which mouse button.    |

`IUIValueEvent : IUIEvent` (only the accessors matching the element's value type are meaningful):

| Member                          | Description                                            |
|---------------------------------|--------------------------------------------------------|
| `string OldValue`, `NewValue`   | Previous / new value as text (text inputs, dropdowns). |
| `double OldNumber`, `NewNumber` | Previous / new number (number inputs, sliders).        |
| `bool OldBool`, `NewBool`       | Previous / new state (checkboxes).                     |
| `int OldIndex`, `NewIndex`      | Previous / new index (dropdowns, list selection).      |

`IUIKeyEvent : IUIEvent`:

| Member       | Description                   |
|--------------|-------------------------------|
| `Keys Key`   | The XNA key that was pressed. |
| `bool Shift` | Shift was held.               |
| `bool Ctrl`  | Control was held.             |
| `bool Alt`   | Alt was held.                 |

`IUIRowEvent : IUIClickEvent` (a click on a data grid row, see `IUIDataGrid.OnRowClick`):

| Member    | Description                                                                                       |
|-----------|---------------------------------------------------------------------------------------------------|
| `int Row` | Underlying row index (the index handed to the column delegates), not the display position.        |

## `IUIStyle`

Visual overrides. Every member is optional; a `null` / default value means "use the theme default". Create with
`IStardewUIApi.CreateStyle` and assign to `IUIElement.Style` or `IStardewUIApi.SetDefaultStyle`.

| Member                 | Description                                             |
|------------------------|---------------------------------------------------------|
| `UIFont? Font`         | Font for text (labels, buttons, inputs).                |
| `Color? TextColor`     | Text color.                                             |
| `Color? HoverColor`    | Tint applied to boxes / buttons while hovered.          |
| `Texture2D BoxTexture` | Texture used for 9-slice boxes (panels, buttons).       |
| `Rectangle? BoxSource` | Source rectangle inside `BoxTexture`.                   |
| `float? BoxScale`      | Scale applied to the 9-slice border.                    |
| `int? Padding`         | Inner padding for boxes.                                |
| `bool? TextShadow`     | Draw text with a shadow.                                |
| `string ClickSound`    | Sound cue played on click (empty string = none).        |
| `string HoverSound`    | Sound cue played when the cursor enters (empty = none). |

## `IUIElement`

Common surface of every element in a menu tree.

| Member                                                       | Description                                                                                             |
|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| `string Id`                                                  | Consumer-chosen id (unique within its menu).                                                            |
| `IUIContainer Parent`                                        | Parent container, or `null` for the menu root.                                                          |
| `IUIMenu Menu`                                               | The menu this element belongs to.                                                                       |
| `Rectangle Bounds`                                           | Absolute bounds in UI pixels, valid after layout.                                                       |
| `bool Visible`                                               | Whether the element is drawn and hit-tested.                                                            |
| `bool Enabled`                                               | Whether the element accepts input (disabled elements draw greyed).                                      |
| `Func<string> Tooltip`                                       | Tooltip body, evaluated when shown. `null` disables the tooltip.                                        |
| `Func<string> TooltipTitle`                                  | Optional bold tooltip title.                                                                            |
| `object Tag`                                                 | Free-form consumer data.                                                                                |
| `IUIStyle Style`                                             | Visual overrides for this element (`null` = inherit).                                                   |
| `int MarginLeft`, `MarginTop`, `MarginRight`, `MarginBottom` | Outer margins in UI pixels.                                                                             |
| `void SetMargin(int all)`                                    | Set all four margins.                                                                                   |
| `void SetMargin(int horizontal, int vertical)`               | Set horizontal (left/right) and vertical (top/bottom) margins.                                          |
| `void SetMargin(int left, int top, int right, int bottom)`   | Set each margin.                                                                                        |
| `int? Width`                                                 | Explicit width in UI pixels, or `null` for "size to content".                                           |
| `int? Height`                                                | Explicit height in UI pixels, or `null` for "size to content".                                          |
| `int? MinWidth`, `int? MaxWidth`                             | Bounds on the width when `Width` is not set (`null` = none). `MinWidth` wins when they conflict; the element can overflow its slot to honour it. |
| `UIAlign HorizontalAlign`                                    | Horizontal alignment inside the slot given by the parent.                                               |
| `UIAlign VerticalAlign`                                      | Vertical alignment inside the slot given by the parent.                                                 |
| `int X`                                                      | X position, only used when the parent is an `IUICanvas`.                                                |
| `int Y`                                                      | Y position, only used when the parent is an `IUICanvas`.                                                |
| `int Row`                                                    | Grid row, only used when the parent is an `IUIGrid`.                                                    |
| `int Column`                                                 | Grid column, only used when the parent is an `IUIGrid`.                                                 |
| `int RowSpan`                                                | Grid row span (default 1).                                                                              |
| `int ColumnSpan`                                             | Grid column span (default 1).                                                                           |
| `bool IsFocused`                                             | `true` while this element owns keyboard focus.                                                          |
| `bool IsHovered`                                             | `true` while the cursor is over this element.                                                           |
| `void Focus()`                                               | Give this element keyboard focus (no-op if it is not focusable).                                        |
| `void InvalidateLayout()`                                    | Request a layout pass before the next draw.                                                             |
| `Action<IUIClickEvent> OnClick`                              | Left click on the element (or bubbling from a child).                                                   |
| `Action<IUIClickEvent> OnRightClick`                         | Right click on the element (or bubbling from a child).                                                  |
| `Action<IUIElement> OnHover`                                 | Cursor entered the element.                                                                             |
| `Action<IUIElement> OnHoverEnd`                              | Cursor left the element.                                                                                |
| `Action<IUIElement> OnFocus`                                 | Element gained keyboard focus.                                                                          |
| `Action<IUIElement> OnBlur`                                  | Element lost keyboard focus.                                                                            |
| `Func<IUIKeyEvent, bool> OnKey`                              | Raised for key presses while focused (or bubbling from a focused child). Return `true` to mark handled. |
| `Action<SpriteBatch, Rectangle> OnDrawExtra`                 | Called after the element drew itself, with its absolute bounds. Draw custom decorations here.           |
| `Action<SpriteBatch, Rectangle> OnDrawOverlay`               | Called in the overlay pass (on top of everything else in the menu), with the element's absolute bounds. |
| `bool Sealed`                                                | Opt this element (and its descendants) out of modification by other mods: hidden from their `Find`, and their `Add*` / `Remove` on the subtree throw (see [Extension slots and screen context](UI-Framework-CSharp-Guide#extension-slots-and-screen-context)). |
| `IUITooltip RichTooltip`                                     | Rich tooltip built with `CreateTooltip`; when set it replaces `Tooltip` / `TooltipTitle`, `null` shows the plain tooltip. |
| `Func<string> AccessibleName`                                | Screen reader description override (`null` = the framework's "`<type>: <label / text / value>`" description). |

## Containers

`IUIContainer : IUIElement` (an element that holds children):

| Member                           | Description                                                                             |
|----------------------------------|-----------------------------------------------------------------------------------------|
| `int ChildCount`                 | Number of direct children.                                                              |
| `IUIElement GetChild(int index)` | Get the child at `index` (in add order).                                                |
| `void Add(IUIElement child)`     | Re-parent an existing element under this container (it is removed from its old parent). |
| `void Remove(IUIElement child)`  | Remove a direct child.                                                                  |
| `void Clear()`                   | Remove all children.                                                                    |

`IUIPanel : IUIContainer` (a box with padding and an optional 9-slice background; children overlap and fill the
padded area):

| Member         | Description                  |
|----------------|------------------------------|
| `bool DrawBox` | Draw the 9-slice background. |
| `int Padding`  | Inner padding in UI pixels.  |

`IUIStack : IUIContainer` (lays children out in a row or column):

| Member              | Description                                                           |
|---------------------|-----------------------------------------------------------------------|
| `bool Horizontal`   | Row (`true`) or column (`false`).                                     |
| `int Spacing`       | Gap between children in UI pixels.                                    |
| `UIAlign Alignment` | Default cross-axis alignment for children that did not set their own. |
| `bool Wrap`         | Rows only: start a new line when the next child doesn't fit the width, with `Spacing` between lines too (default `false`). A wrapping row is only as narrow as its widest child, so it never pins a window's minimum width. |

`IUIGrid : IUIContainer` (rows and columns; track definitions are comma separated: `auto`, `120px` or `120`, `*`,
`2*`; children pick a cell through `IUIElement.Row`, `Column` and the span properties):

| Member              | Description                       |
|---------------------|-----------------------------------|
| `string Columns`    | Column track definitions.         |
| `string Rows`       | Row track definitions.            |
| `int ColumnSpacing` | Gap between columns in UI pixels. |
| `int RowSpacing`    | Gap between rows in UI pixels.    |

`IUICanvas : IUIContainer` places children at explicit `IUIElement.X` / `Y` offsets and adds no members of its own.

`IUIScrollView : IUIContainer` (clips and scrolls its content vertically):

| Member                      | Description                                                                       |
|-----------------------------|-----------------------------------------------------------------------------------|
| `int ViewportHeight`        | Visible height in UI pixels.                                                      |
| `int ScrollOffset`          | Current scroll offset in UI pixels (0 = top).                                     |
| `int MaxScroll`             | Largest valid `ScrollOffset`.                                                     |
| `int ScrollStep`            | Pixels moved per wheel notch / arrow click.                                       |
| `bool ShowScrollbar`        | Draw the scrollbar.                                                               |
| `Action<int> OnScroll`      | Raised after the offset changed; argument is the delta in pixels (negative = up). |
| `void ScrollTo(int offset)` | Scroll to an absolute offset.                                                     |
| `void ScrollBy(int delta)`  | Scroll by a relative amount.                                                      |

`IUIList : IUIContainer` (virtualized list: only the visible rows exist as elements; rows are rebuilt through the
`buildRow` delegate given to `AddList` whenever they scroll into a new index):

| Member                                 | Description                                                                  |
|----------------------------------------|------------------------------------------------------------------------------|
| `int RowHeight`                        | Height of one row in UI pixels.                                              |
| `int VisibleRows`                      | Number of rows shown at once.                                                |
| `int FirstVisibleIndex`                | Index of the first visible row.                                              |
| `int ItemCount`                        | Number of items reported by the data source at the last refresh.             |
| `bool Selectable`                      | Whether clicking a row selects it.                                           |
| `int SelectedIndex`                    | Selected item index or -1.                                                   |
| `Action<IUIValueEvent> OnValueChanged` | Raised when `SelectedIndex` changes (`IUIValueEvent.OldIndex` / `NewIndex`). |
| `Action<int> OnScroll`                 | Raised after scrolling; argument is the row delta.                           |
| `void Refresh()`                       | Re-query the item count and rebuild visible rows.                            |
| `void ScrollTo(int firstIndex)`        | Make `firstIndex` the first visible row.                                     |

## Leaves

`IUILabel : IUIElement` (text):

| Member              | Description                                             |
|---------------------|---------------------------------------------------------|
| `Func<string> Text` | Text, evaluated every frame.                            |
| `bool Shrink`       | Single-line only: may shorten its text with "..." to fit a narrow space (default `false`). |
| `UIFont Font`       | Font.                                                   |
| `Color? Color`      | Text color (`null` = style / theme).                    |
| `bool Shadow`       | Draw with a shadow.                                     |
| `bool Wrap`         | Wrap to the available width (or to `IUIElement.Width`). |
| `UIAlign TextAlign` | Horizontal text alignment inside the label's bounds.    |
| `float Scale`       | Text scale.                                             |
| `bool RichText`     | Parse markup in `Text`: `[color=...]...[/color]` (`#RRGGBB[AA]`, `R,G,B[,A]`, an XNA color name or `grey`), `[b]...[/b]`, `[icon=(O)24]`, `[link=name]...[/link]`; `[[` / `]]` are literal brackets. Default `false`. |
| `Action<string> OnLink` | Raised with the link name when a `[link=name]` span is clicked (`RichText` only).             |

`IUIImage : IUIElement` (a texture, or a region of one):

| Member              | Description                                |
|---------------------|--------------------------------------------|
| `Texture2D Texture` | Texture to draw.                           |
| `Rectangle? Source` | Source rectangle (`null` = whole texture). |
| `float Scale`       | Draw scale.                                |
| `Color Tint`        | Tint color.                                |

`IUIButton : IUIElement` (a clickable box with text and/or an icon):

| Member                  | Description                                                    |
|-------------------------|----------------------------------------------------------------|
| `Func<string> Text`     | Button text.                                                   |
| `bool Shrink`           | May shorten its text with "..." to fit a narrow space (default `false`). |
| `UIFont Font`           | Font.                                                          |
| `Texture2D Icon`        | Optional icon texture.                                         |
| `Rectangle? IconSource` | Source rectangle of the icon.                                  |
| `float IconScale`       | Icon scale.                                                    |
| `string ClickSound`     | Sound cue on click (`null` = theme default, empty = none).     |
| `string HoverSound`     | Sound cue when hovered (`null` = theme default, empty = none). |
| `bool DrawBox`          | Draw the 9-slice box behind the content.                       |
| `bool RichText`         | Parse markup in `Text` (same syntax as `IUILabel.RichText`; links are not clickable on buttons). Default `false`. |

`IUICheckbox : IUIElement` (a boolean toggle):

| Member                                 | Description                                  |
|----------------------------------------|----------------------------------------------|
| `bool Value`                           | Current state.                               |
| `bool Shrink`                          | May shorten its label with "..." to fit a narrow space (default `false`). |
| `Func<string> Label`                   | Optional text drawn to the right of the box. |
| `string ClickSound`                    | Sound cue on click.                          |
| `Action<IUIValueEvent> OnValueChanged` | Raised when the state changes.               |

`IUITextInput : IUIElement` (single-line text entry):

| Member                                 | Description                                                                           |
|----------------------------------------|---------------------------------------------------------------------------------------|
| `string Value`                         | Current text.                                                                         |
| `Func<string> Placeholder`             | Text shown while empty.                                                               |
| `int MaxLength`                        | Maximum characters (0 = unlimited).                                                   |
| `Func<string, bool> Validate`          | Called with the prospective new value before it is applied; return `false` to reject. |
| `Texture2D Texture`                    | Custom box texture (`null` = vanilla text box).                                       |
| `Action<IUIValueEvent> OnValueChanged` | Raised when the text changes.                                                         |
| `Action<IUIElement> OnSubmit`          | Raised when Enter is pressed while focused.                                           |

`IUINumberInput : IUIElement` (numeric entry with clamping, stepping (Up/Down keys, wheel) and validation):

| Member                                 | Description                                                                           |
|----------------------------------------|---------------------------------------------------------------------------------------|
| `double Value`                         | Current value.                                                                        |
| `double Min`, `Max`                    | Range.                                                                                |
| `double Step`                          | Increment for Up/Down and the wheel.                                                  |
| `bool Clamp`                           | Keep the value inside `Min` / `Max`. While typing, a number still short of the range ("1" on the way to "12" with a minimum of 5) stays uncommitted; Enter and focus loss commit it clamped. |
| `int Decimals`                         | Decimal places accepted / displayed (0 = integers only).                              |
| `Func<double, bool> Validate`          | Called with the prospective new value before it is applied; return `false` to reject. |
| `Texture2D Texture`                    | Custom box texture (`null` = vanilla text box).                                       |
| `Action<IUIValueEvent> OnValueChanged` | Raised when the value changes.                                                        |
| `Action<IUIElement> OnSubmit`          | Raised when Enter is pressed while focused.                                           |

`IUIDropdown : IUIElement` (pick one of several string choices):

| Member                                 | Description                                                  |
|----------------------------------------|--------------------------------------------------------------|
| `int SelectedIndex`                    | Index of the selected choice.                                |
| `bool Shrink`                          | May shorten the shown choice with "..." to fit a narrow space (default `false`; otherwise its minimum shows every choice whole). |
| `string SelectedValue`                 | Value of the selected choice.                                |
| `int MaxVisible`                       | Rows shown at once when open (the list scrolls beyond that, with a scroll indicator). |
| `bool IsOpen`                          | Whether the list is open.                                    |
| `void Open()`, `void Close()`          | Open / close the list. A list opened with the mouse holds focus while open (the arrows move the highlight) and gives it back when it closes. |
| `void RefreshChoices()`                | Re-evaluate the choices / labels delegates.                  |
| `int ChoiceCount`                      | Number of choices.                                           |
| `string GetChoice(int index)`          | Value at `index`.                                            |
| `string GetLabel(int index)`           | Label at `index`.                                            |
| `Action<IUIValueEvent> OnValueChanged` | Raised when the selection changes.                           |
| `Action<int> OnScroll`                 | Raised when the open list scrolls.                           |

`IUISlider : IUIElement` (a horizontal slider over a numeric range):

| Member                                 | Description                      |
|----------------------------------------|----------------------------------|
| `double Value`                         | Current value.                   |
| `double Min`, `Max`                    | Range.                           |
| `double Step`                          | Snap increment (0 = continuous). |
| `Action<IUIValueEvent> OnValueChanged` | Raised when the value changes.   |

`IUISpacer : IUIElement` (empty space, optionally drawn as a divider line):

| Member      | Description          |
|-------------|----------------------|
| `bool Line` | Draw a divider line. |

## `IUICustomComponent`

See [Custom components](UI-Framework-CSharp-Guide#custom-components) above for the member table.

## `IUIMenuOptions`

Initial settings for `IStardewUIApi.CreateMenu(string, IUIMenuOptions)`. All of these can also be changed later on
the menu.

| Member                 | Description                                                        |
|------------------------|--------------------------------------------------------------------|
| `Func<string> Title`   | Title text (`null` = no title).                                    |
| `int? Width`           | Fixed width, or `null` to fit content.                             |
| `int? Height`          | Fixed height, or `null` to fit content.                            |
| `bool ShowCloseButton` | Show the vanilla close button (default `true`).                    |
| `bool Modal`           | Block clicks outside the menu (default `true`).                    |
| `bool DimBackground`   | Darken the screen behind the menu (default `true`).                |
| `UIAnchor Anchor`      | Placement (default `Center`).                                      |
| `int X`, `int Y`       | Position used with `UIAnchor.Explicit`.                            |
| `bool DrawBox`         | Draw the vanilla dialogue box behind the content (default `true`). |
| `int Padding`          | Inner padding between the box border and the root container.       |
| `bool CloseOnEscape`   | Escape (or the menu key) closes the menu (default `true`).         |
| `bool PlayerLayout`    | Let the player move / collapse / resize the window (default `true`). |
| `bool Resizable`       | Let the player resize the window even when it fits its content (default `false`; fixed-size windows are always resizable). |

## `IUIMenu`

A screen. Build its tree under `Root`, then `Open`.

| Member                              | Description                                                                            |
|-------------------------------------|----------------------------------------------------------------------------------------|
| `string Id`                         | The id given to `CreateMenu`.                                                          |
| `IUIStack Root`                     | Root container (a vertical `IUIStack`).                                                |
| `bool IsOpen`                       | Whether the menu is currently hosted by the game.                                      |
| `Func<string> Title`                | Title text.                                                                            |
| `int? Width`, `int? Height`         | Fixed size, or `null` to fit content.                                                  |
| `bool ShowCloseButton`              | Show the vanilla close button.                                                         |
| `bool Modal`                        | Block clicks outside the menu.                                                         |
| `bool DimBackground`                | Darken the screen behind the menu.                                                     |
| `UIAnchor Anchor`, `int X`, `int Y` | Placement.                                                                             |
| `bool DrawBox`                      | Draw the vanilla dialogue box.                                                         |
| `int Padding`                       | Inner padding.                                                                         |
| `bool CloseOnEscape`                | Escape (or the menu key) closes the menu.                                              |
| `Rectangle Bounds`                  | Absolute bounds of the menu box, valid while open.                                     |
| `IUIButton DefaultButton`           | Button clicked when Enter is pressed and no focused element consumed it.               |
| `IUIButton CancelButton`            | Button clicked when Escape is pressed (instead of closing).                            |
| `Action<IUIMenu> OnOpen`            | Raised after the menu opened.                                                          |
| `Action<IUIMenu> OnClose`           | Raised after the menu closed.                                                          |
| `Action<IUIMenu, double> OnUpdate`  | Every tick while open, with elapsed milliseconds.                                      |
| `Func<IUIKeyEvent, bool> OnKey`     | Key presses not handled by any element. Return `true` to mark handled.                 |
| `Action<int> OnScroll`              | Scroll wheel not handled by any element (positive = up).                               |
| `void Open(bool force)`             | Open as the active menu. Does nothing unless the player is free, or `force` is `true`. |
| `void OpenAsChild(IUIMenu parent)`  | Open as a child of another (open) framework menu.                                      |
| `void Close()`                      | Close the menu.                                                                        |
| `void InvalidateLayout()`           | Request a layout pass before the next draw.                                            |
| `IUIElement Find(string id)`        | Find an element by id anywhere in the tree, or `null`.                                 |
| `void SetPosition(int x, int y)`    | Move the menu (sets `Anchor` to `Explicit`).                                           |
| `bool PlayerLayout`                 | Let the player move / collapse / resize the window; persists per save (default `true`, needs `DrawBox`). |
| `bool Resizable`                    | Let the player resize the window even when it fits its content (default `false`, needs `PlayerLayout`). |

## Slot interfaces

`IUISlot : IUIContainer` (an extension slot from `AddSlot`: a stack-like container the framework fills with one
child container per contributing mod whenever the menu opens; the framework manages `Visible`: shown while it has
contributions and `VisiblePredicate`, if any, returns true):

| Member                         | Description                                                                    |
|--------------------------------|--------------------------------------------------------------------------------|
| `bool Horizontal`              | Layout hint: lay contributions out in a row instead of a column (default `false`). |
| `bool Wrap`                    | With `Horizontal`: contributions flow onto new lines when they don't fit (default `false`). |
| `int? MaxHeight`               | Layout hint: cap the slot's measured height in UI pixels (`null` = unlimited).  |
| `Func<bool> VisiblePredicate`  | Evaluated every tick; `false` hides the slot (`null` = always visible).         |
| `int MaxContributions`         | Most contributions accepted, in priority order (0 = unlimited).                 |
| `string[] VetoedContributors`  | Mod ids whose contributions are skipped (`null` = none).                        |

`IUISlotInfo` (a declared slot as reported by `ListSlots`):

| Member               | Description                            |
|----------------------|----------------------------------------|
| `string OwnerModId`  | Mod that owns the menu.                |
| `string MenuId`      | Id of the menu.                        |
| `string SlotId`      | Id of the slot.                        |
| `bool Horizontal`    | The slot's row / column hint.          |
| `int? MaxHeight`     | The slot's height cap.                 |

`IUIScreenContext` (what a menu owner chose to share with contributors through the `Expose*` / `Publish` members;
nothing else of the owner is reachable; values are read live):

| Member                                                | Description                                                                                        |
|-------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `string OwnerModId`                                   | Mod that owns the menu.                                                                            |
| `string MenuId`                                       | Id of the menu (unique within the owner).                                                          |
| `string[] Keys`                                       | Keys of every exposed value (string, number and bool).                                             |
| `bool HasValue(string key)`                           | Whether a value (of any kind) is exposed under `key`.                                              |
| `string GetString(string key)`                        | Exposed string value; numbers and bools are converted (invariant culture). Empty string when unknown. |
| `double GetNumber(string key)`                        | Exposed number; strings are parsed (invariant culture) and bools map to 1 / 0. 0 when unknown.     |
| `bool GetBool(string key)`                            | Exposed bool; strings are parsed and numbers are true when non-zero. False when unknown.           |
| `bool HasCommand(string command)`                     | Whether the owner exposed `command`.                                                               |
| `void Invoke(string command)`                         | Run an exposed command (no-op when unknown; a faulting command is logged against the owner and muted). |
| `void Subscribe(string eventName, Action handler)`    | Run `handler` whenever the owner publishes `eventName`.                                            |
| `void Unsubscribe(string eventName, Action handler)`  | Stop a handler registered through `Subscribe`.                                                     |

## Composite interfaces

`IUICompositeArgs` (string-keyed bag of proxy-safe values handed to a composite's builder; getters return a default
(`""`, 0, `false`, `null`) when the key is missing or holds a value of another type):

| Member                                                    | Description                                                                             |
|-----------------------------------------------------------|-----------------------------------------------------------------------------------------|
| `void SetString(string key, string value)`                | Store a string.                                                                         |
| `void SetNumber(string key, double value)`                | Store a number.                                                                         |
| `void SetBool(string key, bool value)`                    | Store a flag.                                                                           |
| `void SetAction(string key, Action value)`                | Store a command.                                                                        |
| `void SetGetter(string key, Func<string> value)`          | Store a string getter.                                                                  |
| `void SetSetter(string key, Action<string> value)`        | Store a string setter.                                                                  |
| `void SetNumberGetter(string key, Func<double> value)`    | Store a number getter.                                                                  |
| `void SetNumberSetter(string key, Action<double> value)`  | Store a number setter.                                                                  |
| `void SetObject(string key, object value)`                | Store any object; it crosses the API unproxied, so only share types both mods know.     |
| `string GetString(string key)`                            | Read a string.                                                                          |
| `double GetNumber(string key)`                            | Read a number.                                                                          |
| `bool GetBool(string key)`                                | Read a flag.                                                                            |
| `Action GetAction(string key)`                            | Read a command.                                                                         |
| `Func<string> GetGetter(string key)`                      | Read a string getter.                                                                   |
| `Action<string> GetSetter(string key)`                    | Read a string setter.                                                                   |
| `Func<double> GetNumberGetter(string key)`                | Read a number getter.                                                                   |
| `Action<double> GetNumberSetter(string key)`              | Read a number setter.                                                                   |
| `object GetObject(string key)`                            | Read an object.                                                                         |
| `bool Has(string key)`                                    | Whether any value is stored under `key`.                                                |
| `string[] Keys`                                           | Every stored key.                                                                       |

`IUICompositeHost : IUIContainer` (the container a composite builder fills; children are laid out in a column; what
the builder exposes here is what the composite's user reaches through `IUIComposite`):

| Member                                              | Description                                                    |
|-----------------------------------------------------|----------------------------------------------------------------|
| `void Expose(string key, Func<string> value)`       | Publish a read-only string value under `key`.                  |
| `void ExposeNumber(string key, Func<double> value)` | Publish a read-only number under `key`.                        |
| `void ExposeBool(string key, Func<bool> value)`     | Publish a read-only boolean under `key`.                       |
| `void ExposeCommand(string key, Action command)`    | Publish a command the user can run with `IUIComposite.Invoke`. |
| `void Publish(string eventName)`                    | Notify every `IUIComposite.Subscribe` handler of `eventName`.  |

`IUIComposite : IUIContainer` (an instance of a composite from `AddComposite`: the same container the builder
filled, plus the values, commands and events the builder exposed):

| Member                                              | Description                                                             |
|-----------------------------------------------------|-------------------------------------------------------------------------|
| `string CompositeName`                              | The global name it was created from.                                    |
| `IUICompositeArgs Args`                             | The arguments it was created with (edit them and `Rebuild` to apply).   |
| `void Rebuild()`                                    | Clear the children and run the builder again.                           |
| `string GetValue(string key)`                       | Read an exposed string value (empty when not exposed).                  |
| `double GetNumber(string key)`                      | Read an exposed number (0 when not exposed).                            |
| `bool GetBool(string key)`                          | Read an exposed boolean (`false` when not exposed).                     |
| `void Invoke(string command)`                       | Run an exposed command (no-op when not exposed).                        |
| `bool HasCommand(string command)`                   | Whether the builder exposed `command`.                                  |
| `void Subscribe(string eventName, Action handler)`  | Run `handler` whenever the composite publishes `eventName`.             |

## `IUITooltip`

A tooltip built from blocks, drawn in a vanilla box sized to its content. Every method returns the builder so calls
chain; line text supports the `IUILabel.RichText` markup; delegates are evaluated each frame the tooltip is visible.
Create with `CreateTooltip()` and assign to `IUIElement.RichTooltip`.

| Member                                                      | Description                                                               |
|-------------------------------------------------------------|---------------------------------------------------------------------------|
| `IUITooltip Title(Func<string> title)`                      | Bold title drawn in the dialogue font.                                    |
| `IUITooltip Line(Func<string> text)`                        | A line of (rich) text in the default text color.                          |
| `IUITooltip Line(Func<string> text, Color color)`           | A line of (rich) text in `color`.                                         |
| `IUITooltip Icon(Texture2D texture, Rectangle? source, float scale)` | A block icon drawn on its own row.                               |
| `IUITooltip Item(string qualifiedItemId)`                   | A vanilla item's sprite and display name on one row (qualified id, e.g. `(O)24`). |
| `IUITooltip ItemInstance(Func<Item> item)`                  | An item instance's sprite, drawn with `drawInMenu` so tints are kept, and its display name. Null skips the row. |
| `IUITooltip Divider()`                                      | A horizontal rule.                                                        |
| `IUITooltip Money(Func<int> amount)`                        | A coin icon followed by the amount, like vanilla shop tooltips.           |
| `IUITooltip MaxWidth(int px)`                               | Wrap lines wider than this many UI pixels (0 = only the screen limits the width). |
| `IUITooltip Clear()`                                        | Remove every block.                                                       |

## Data grid interfaces

`IUIDataGridColumn` (one column of an `IUIDataGrid`; every row delegate receives the underlying row index):

| Member                                  | Description                                                                                                      |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `string Id`                             | Id given to `IUIDataGrid.AddColumn`.                                                                             |
| `Func<string> Header`                   | Header text, evaluated every frame.                                                                              |
| `string Width`                          | Track width: `auto`, `120px`, `*` or `2*` (star columns share the leftover width). A drag resize turns it into pixels. |
| `bool Sortable`                         | Clicking the header sorts by this column (toggles ascending / descending).                                       |
| `bool Resizable`                        | The divider right of the header can be dragged to resize the column.                                             |
| `int MinWidth`                          | Smallest width in UI pixels (resize floor, also applied to the resolved track).                                  |
| `UIAlign Align`                         | Horizontal alignment of the header and of the default text cells.                                                |
| `Func<int, string> Text`                | Cell text for a row index (used when `BuildCell` is `null`; also the default sort key). A delegate that throws is muted for that row only. |
| `Func<int, string> SortKey`             | String sort key for a row index (`null` = sort by `Text`). Ignored when `SortNumber` is set.                     |
| `Func<int, double> SortNumber`          | Numeric sort key for a row index; when set the column sorts numerically.                                         |
| `Action<int, IUIContainer> BuildCell`   | Custom cell renderer: build elements into the cell container instead of a text label.                            |
| `Func<int, string> CellTooltip`         | Tooltip for a cell (`null` = none; an empty string hides the tooltip for that row). A delegate that throws is muted for that row only. |

`IUIDataGrid : IUIContainer` (virtualized table with a header row, sortable / resizable columns, filtering, row
selection and keyboard navigation; rows are addressed by their **underlying** index, sorting and filtering only
change the display order; only the visible rows exist as elements):

| Member                                                    | Description                                                                                                                   |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `int RowHeight`                                           | Height of one row in UI pixels.                                                                                               |
| `int VisibleRows`                                         | Number of rows shown at once.                                                                                                 |
| `int FirstVisibleIndex`                                   | Display position (after filter / sort) of the first visible row.                                                              |
| `int RowCount`                                            | Number of rows shown after filtering (at the last refresh).                                                                   |
| `IUIDataGridColumn AddColumn(string id, Func<string> header, string width)` | Append a column; `width` uses the track syntax (`auto`, `120px`, `*`, `2*`).                                |
| `void RemoveColumn(string columnId)`                      | Remove a column by id (no-op when unknown).                                                                                   |
| `int ColumnCount`                                         | Number of columns.                                                                                                            |
| `IUIDataGridColumn GetColumn(int index)`                  | Column at `index`.                                                                                                            |
| `IUIDataGridColumn FindColumn(string columnId)`           | Find a column by id, or `null`.                                                                                               |
| `Action<string, int> OnColumnResized`                     | Raised after a drag resize with the column id and its new width in pixels.                                                    |
| `string SortColumn`                                       | Id of the column the rows are sorted by, or an empty string.                                                                  |
| `bool SortDescending`                                     | Whether the sort is descending.                                                                                               |
| `void Sort(string columnId, bool descending)`             | Sort by a column (an unknown id clears the sort).                                                                             |
| `void ClearSort()`                                        | Remove the sort.                                                                                                              |
| `Func<int, bool> Filter`                                  | Row predicate (underlying index); `null` shows every row. Call `Refresh` after changing what it returns.                      |
| `void Refresh()`                                          | Re-query the row count, re-run the filter and sort, rebuild the visible rows. Selection is kept by underlying index.          |
| `bool Selectable`                                         | Whether clicking a row selects it.                                                                                            |
| `bool MultiSelect`                                        | Ctrl-click toggles a row, Shift-click selects a range.                                                                        |
| `int SelectedRow`                                         | Primary selected row (underlying index) or -1. Setting it replaces the selection without raising events.                      |
| `int[] SelectedRows`                                      | Every selected row (underlying indices) in display order. Setting it replaces the selection without raising events.           |
| `void ClearSelection()`                                   | Deselect every row.                                                                                                           |
| `Action<IUIValueEvent> OnValueChanged`                    | Raised when the user changes the selection (`OldIndex` / `NewIndex` are underlying indices of the primary row).               |
| `Action<IUIRowEvent> OnRowClick`                          | Raised for every click on a row (left or right), after selection was applied.                                                 |
| `Action<int> OnRowActivated`                              | Raised on a double-click on a row or Enter with a selected row; the argument is the underlying index.                         |
| `Func<int, IUITooltip> RowTooltip`                        | Rich tooltip for a whole row (underlying index), built with `CreateTooltip`; evaluated when the row is (re)built.             |
| `Action<int> OnScroll`                                    | Raised after scrolling; argument is the row delta.                                                                            |
| `void ScrollToRow(int row)`                               | Scroll so the underlying row is visible (no-op when it is filtered out).                                                      |
| `string ScrollSound`                                      | Scroll sound cue (`null` = default, empty = silent).                                                                          |
| `string SelectSound`                                      | Selection sound cue (`null` = default, empty = silent).                                                                       |
| `string SortSound`                                        | Sort sound cue (`null` = default, empty = silent).                                                                            |

## Signal and form interfaces

`IUISignal` (a reactive value; one stored value exposed through three typed views, the setter used last decides the
kind and the other views convert from it; reading a signal while an `IUIComputed` is computing registers it as a
dependency):

| Member                            | Description                                                                              |
|-----------------------------------|------------------------------------------------------------------------------------------|
| `string Value`                    | The value as text.                                                                       |
| `double Number`                   | The value as a number.                                                                   |
| `bool Flag`                       | The value as a flag.                                                                     |
| `int Version`                     | Incremented on every change; bound elements re-render only when it moves.                |
| `void Subscribe(Action handler)`  | Run `handler` after the value changed (once per change, after the write completed).      |
| `void Unsubscribe(Action handler)` | Stop a handler.                                                                         |

`IUIComputed` (a value derived from signals and other computeds with automatic dependency tracking; lazy and cached,
recomputed on the next read after a dependency changed; a dependency cycle is logged and the stale value kept):

| Member                            | Description                                                                              |
|-----------------------------------|------------------------------------------------------------------------------------------|
| `string Value`                    | The value as text.                                                                       |
| `double Number`                   | The value as a number.                                                                   |
| `bool Flag`                       | The value as a flag.                                                                     |
| `int Version`                     | Incremented whenever the computed is invalidated by a dependency.                        |
| `void Subscribe(Action handler)`  | Run `handler` after the computed was invalidated (once per batch of changes).            |
| `void Unsubscribe(Action handler)` | Stop a handler.                                                                         |

`IUIForm : IUIContainer` (a form generated by `AddForm`; edits write straight into the model, the form keeps a
snapshot for `Cancel` and an undo / redo history of every committed change; Ctrl+Z / Ctrl+Y while a field is
focused undo / redo):

| Member                                     | Description                                                                                   |
|--------------------------------------------|-----------------------------------------------------------------------------------------------|
| `bool IsDirty`                             | `true` while any property differs from the last `Save` (or the initial snapshot).             |
| `bool CanUndo`                             | Whether there is a change to undo.                                                            |
| `bool CanRedo`                             | Whether there is a change to redo.                                                            |
| `void Undo()`                              | Undo the last committed change.                                                               |
| `void Redo()`                              | Redo the last undone change.                                                                  |
| `void Save()`                              | Accept the current values: clears the dirty state and the history, raises `OnSaved`.          |
| `void Cancel()`                            | Restore the snapshot into the model, refresh the controls, raise `OnCancelled`.               |
| `void Refresh()`                           | Re-read the model into the controls (after changing it from code) and clear validation messages. |
| `Action<IUIForm> OnSaved`                  | Raised by `Save`.                                                                             |
| `Action<IUIForm> OnCancelled`              | Raised by `Cancel`.                                                                           |
| `Action<IUIForm> OnChanged`                | Raised after every committed edit, undo, redo or cancel.                                      |
| `bool ShowButtons`                         | Show the Save / Cancel / Undo / Redo button row (default `true`).                             |
| `IUIElement FieldFor(string propertyName)` | The input element generated for a property, or `null`.                                        |

## `IUIHud`

A HUD widget (see [HUD widgets and toasts](UI-Framework-CSharp-Guide#hud-widgets-and-toasts)).

| Member                            | Description                                                                          |
|-----------------------------------|--------------------------------------------------------------------------------------|
| `string Id`                       | The id given to `CreateHud`.                                                         |
| `IUIStack Root`                   | Root container (a vertical `IUIStack`).                                              |
| `bool Visible`                    | Consumer switch (default `true`).                                                    |
| `UIAnchor Anchor`                 | Screen corner / edge the widget hangs from (default `TopLeft`).                      |
| `int X`, `int Y`                  | Offset added to the anchor position (positive = right / down); verbatim position for `Explicit`. |
| `int? Width`, `int? Height`       | Fixed size, or `null` to fit content.                                                |
| `bool DrawBox`                    | Draw a vanilla panel box with padding behind the content (default `true`).           |
| `bool ShowOverMenus`              | Keep the widget drawn on top of an open menu, like toasts (default `false`: hidden while a menu is open). It takes no input over a menu. |
| `float Opacity`                   | Opacity of the box, 0..1 (default 1); content is always opaque.                      |
| `bool Interactive`                | Receive hover / clicks while no menu is open and let the player drag the widget.     |
| `Func<bool> ShowWhen`             | Evaluated every tick; `false` hides the widget (`null` = always).                    |
| `Action<IUIHud, double> OnUpdate` | Every tick while shown, with elapsed milliseconds.                                   |
| `Rectangle Bounds`                | Absolute bounds of the box, valid after the first draw.                              |
| `IUIElement Find(string id)`      | Find an element by id anywhere in the tree, or `null`.                               |
| `void InvalidateLayout()`         | Request a layout pass before the next draw.                                          |

## `IStardewUIApi`

Entry point. One instance per consumer mod; every id you register is private to your mod.

| Member                                                                                                                                                | Description                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `string ApiVersion`                                                                                                                                   | Semantic version of the installed framework (its manifest version).                                   |
| `IUIMenuOptions CreateMenuOptions()`                                                                                                                  | New options bag with the defaults listed under `IUIMenuOptions`.                                      |
| `IUIMenu CreateMenu(string id, IUIMenuOptions options)`                                                                                               | Create (or replace) a menu.                                                                           |
| `IUIMenu CreateMenu(string id)`                                                                                                                       | Create a menu with default options.                                                                   |
| `IUIMenu GetMenu(string id)`                                                                                                                          | Look up one of your menus, or `null`.                                                                 |
| `void DestroyMenu(string id)`                                                                                                                         | Close and forget a menu.                                                                              |
| `void OpenMenu(string id)`                                                                                                                            | `Open(false)` on the menu with that id.                                                               |
| `void CloseMenu(string id)`                                                                                                                           | Close the menu with that id.                                                                          |
| `bool IsOpen(string id)`                                                                                                                              | Whether the menu with that id is open.                                                                |
| `IUIStack AddStack(IUIContainer parent, string id, bool horizontal, int spacing)`                                                                     | Add a row / column container.                                                                         |
| `IUIGrid AddGrid(IUIContainer parent, string id, string columns, string rows)`                                                                        | Add a grid; track strings such as `"auto,*,120px"` (`null` falls back to `"*"` / `"auto"`).           |
| `IUIPanel AddPanel(IUIContainer parent, string id, bool drawBox, int padding)`                                                                        | Add a panel with optional box and padding.                                                            |
| `IUICanvas AddCanvas(IUIContainer parent, string id)`                                                                                                 | Add a canvas (explicit `X` / `Y` children).                                                           |
| `IUIScrollView AddScrollView(IUIContainer parent, string id, int viewportHeight)`                                                                     | Add a vertical scroll view.                                                                           |
| `IUIList AddList(IUIContainer parent, string id, int rowHeight, int visibleRows, Func<int> itemCount, Action<int, IUIContainer> buildRow)`            | Add a virtualized list; `buildRow` fills a row container for an index.                                |
| `IUILabel AddLabel(IUIContainer parent, string id, Func<string> text)`                                                                                | Add text (`null` text = empty).                                                                       |
| `IUIImage AddImage(IUIContainer parent, string id, Texture2D texture, Rectangle? source, float scale)`                                                | Add a texture or a region of one.                                                                     |
| `IUIButton AddButton(IUIContainer parent, string id, Func<string> text, Action<IUIClickEvent> onClick)`                                               | Add a button.                                                                                         |
| `IUICheckbox AddCheckbox(IUIContainer parent, string id, Func<bool> get, Action<bool> set)`                                                           | Add a bound checkbox.                                                                                 |
| `IUITextInput AddTextInput(IUIContainer parent, string id, Func<string> get, Action<string> set)`                                                     | Add a bound text input.                                                                               |
| `IUINumberInput AddNumberInput(IUIContainer parent, string id, Func<double> get, Action<double> set, double min, double max, double step, bool clamp)` | Add a bound number input (`min` / `max` are swapped if reversed).                                     |
| `IUIDropdown AddDropdown(IUIContainer parent, string id, Func<string[]> choices, Func<string[]> labels, Func<string> get, Action<string> set)`         | Add a bound dropdown; `labels` may be `null` to display the values.                                   |
| `IUISlider AddSlider(IUIContainer parent, string id, Func<double> get, Action<double> set, double min, double max)`                                   | Add a bound slider (`min` / `max` are swapped if reversed).                                           |
| `IUISpacer AddSpacer(IUIContainer parent, string id, int width, int height)`                                                                          | Add empty space; a width or height of 0 (or less) leaves that axis unset, so the spacer (or its `Line`) stretches. |
| `IUIElement AddCustom(IUIContainer parent, string id, IUICustomComponent implementation)`                                                             | Add a consumer-implemented component.                                                                 |
| `IUIElement Find(IUIMenu menu, string id)`                                                                                                            | Find an element by id anywhere in the menu, or `null`.                                                |
| `void Remove(IUIElement element)`                                                                                                                     | Detach an element from its parent.                                                                    |
| `void InvalidateLayout(IUIMenu menu)`                                                                                                                 | Request a layout pass for the menu.                                                                   |
| `void RegisterHotkey(string id, string keybindList, Action onPressed)`                                                                                | Run `onPressed` when the keybind list (e.g. `"F8"`, `"LeftControl + F8, LeftShift + F9"`) is pressed. |
| `void UnregisterHotkey(string id)`                                                                                                                    | Remove a hotkey.                                                                                      |
| `void BindToggleHotkey(IUIMenu menu, string keybindList)`                                                                                             | Toggle the menu open/closed when the keybind list is pressed (pass an empty string to unbind).        |
| `void SetTooltipDelay(int milliseconds)`                                                                                                              | Tooltip delay for this consumer's menus (pass a negative value to reset to the framework default).    |
| `IUIStyle CreateStyle()`                                                                                                                              | New empty style.                                                                                      |
| `void SetDefaultStyle(IUIStyle style)`                                                                                                                | Default style for every element this consumer creates (`null` = theme).                               |

Slots, composites, themes, accessibility, data grids, signals, forms, HUDs and toasts, in the order they appear in the file:

| Member                                                                                                                                                | Description                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `IUISlot AddSlot(IUIContainer parent, string id)`                                                                                                     | Declare an extension slot other mods can contribute to; emptied and rebuilt from the contributions every time the menu opens, before layout. |
| `IUISlotInfo[] ListSlots(string ownerModId)`                                                                                                          | Every slot declared by that mod's menus, with their layout hints (empty array if none).               |
| `void ContributeTo(string ownerModId, string menuId, string slotId, Action<IUIContainer, IUIScreenContext> build)`                                    | Contribute elements to a slot with priority 0; `build` runs every time the owning menu opens with a container of its own (`"<slotId>.<yourModId>"`) and the owner's screen context. One contribution per (mod, slot). |
| `void ContributeTo(string ownerModId, string menuId, string slotId, int priority, Action<IUIContainer, IUIScreenContext> build)`                      | Same, ordered by ascending `priority`, then by mod id.                                                |
| `void RemoveContribution(string ownerModId, string menuId, string slotId)`                                                                            | Remove your contribution to a slot (takes effect the next time the menu opens).                      |
| `void Expose(IUIMenu menu, string key, Func<string> value)`                                                                                           | Expose a string value of one of your menus to contributors (`GetString`); calling again replaces it, `null` removes it. |
| `void ExposeNumber(IUIMenu menu, string key, Func<double> value)`                                                                                     | Expose a numeric value (`GetNumber`).                                                                 |
| `void ExposeBool(IUIMenu menu, string key, Func<bool> value)`                                                                                         | Expose a boolean value (`GetBool`).                                                                   |
| `void ExposeCommand(IUIMenu menu, string key, Action command)`                                                                                        | Expose a command (`Invoke`); calling again replaces it, `null` removes it.                            |
| `void Publish(IUIMenu menu, string eventName)`                                                                                                        | Raise an event of one of your menus to every contributor that subscribed to it; each handler is guarded. |
| `void OnScreenBuilt(string ownerModId, string menuId, Action<IUIMenu> decorate)`                                                                      | Inspect and adjust a menu after it is built: runs every time it opens, after all slot contributions and before layout; sealed elements are hidden from it. One decorator per (mod, menu); `null` removes it. |
| `IUICompositeArgs CreateCompositeArgs()`                                                                                                              | Create an empty argument bag for `AddComposite`.                                                      |
| `void DefineComposite(string name, Action<IUICompositeHost, IUICompositeArgs> build)`                                                                 | Register a reusable composite under a global name (prefix it with your mod id: `"<ModId>.<Name>"`); defining one of your names again replaces it, a name another mod defined is refused (logged as a warning). |
| `bool HasComposite(string name)`                                                                                                                      | Whether a composite with that name is defined (by any mod).                                           |
| `string[] ListComposites()`                                                                                                                           | Names of every defined composite.                                                                     |
| `void UndefineComposite(string name)`                                                                                                                 | Remove a composite this mod defined (definitions of other mods are left alone).                       |
| `IUIComposite AddComposite(IUIContainer parent, string id, string compositeName, IUICompositeArgs args)`                                              | Instantiate a composite: a host container is added and the builder fills it; an unknown name leaves it empty (logged) until `Rebuild` after it was defined. |
| `IUIElement AddCustom(IUIContainer parent, string id, IUICustomComponent implementation, Action<IUIContainer> build)`                                 | A custom component that embeds built-in elements: `build` runs once with a container (`"<id>.host"`) the component owns; the implementation draws first, the element measures (and reports its minimum width) as the larger of the two. |
| `IUITooltip CreateTooltip()`                                                                                                                          | Create an empty rich tooltip builder; assign it to `IUIElement.RichTooltip`.                          |
| `string[] ListThemes()`                                                                                                                               | Names of the themes defined in the `Mods/6135.UIFramework/Themes` asset (Content Patcher packs can add to it). |
| `string ActiveTheme { get; }`                                                                                                                         | Name of the theme every framework menu currently uses.                                                |
| `void SetTheme(string name)`                                                                                                                          | Switch every framework menu to `name` (one of `ListThemes`) and save it in the framework's config.     |
| `Color ThemeColor(string key)`                                                                                                                        | A color of the active theme: `text`, `disabled-text`, `hover`, `scrollbar`, `border` (unknown keys return the text color). |
| `bool ReducedMotion { get; }`                                                                                                                         | True when the player asked for reduced motion; custom components should skip their own animations then. |
| `void Announce(string text)`                                                                                                                          | Speak `text` through the screen reader (Stardew Access) when one is installed; otherwise nothing happens. |
| `IUIDataGrid AddDataGrid(IUIContainer parent, string id, int rowHeight, int visibleRows, Func<int> rowCount)`                                         | A virtualized table: add columns with `AddColumn`, each reads its cell text for a row index through `Text`; `rowCount` is re-queried every tick and on `Refresh`. |
| `IUISignal Signal(string initial)`                                                                                                                    | Create a signal holding a string (it can also be read / written as a number or a flag).               |
| `IUISignal SignalNumber(double initial)`                                                                                                              | Create a signal holding a number.                                                                     |
| `IUISignal SignalBool(bool initial)`                                                                                                                  | Create a signal holding a flag.                                                                       |
| `IUIComputed Computed(Func<string> compute)`                                                                                                          | Create a lazy, cached value derived from other signals / computeds; every signal read while `compute` runs becomes a dependency. |
| `IUIComputed ComputedNumber(Func<double> compute)`                                                                                                    | Numeric variant of `Computed`.                                                                        |
| `IUIComputed ComputedBool(Func<bool> compute)`                                                                                                        | Boolean variant of `Computed`.                                                                        |
| `void BindText(IUILabel label, IUIComputed source)`                                                                                                   | Show `source` in the label; the label only re-flows when the computed's version changes.              |
| `void BindTextToSignal(IUILabel label, IUISignal source)`                                                                                                     | Show `source` in the label; the label only re-flows when the signal's version changes.                |
| `void BindVisible(IUIElement element, IUIComputed source)`                                                                                            | Drive `Visible` from the computed's `Flag`.                                                           |
| `void BindEnabled(IUIElement element, IUIComputed source)`                                                                                            | Drive `Enabled` from the computed's `Flag`.                                                           |
| `void BindTextInput(IUITextInput input, IUISignal signal)`                                                                                                | Two-way: the input shows the signal and writes it when edited (the setter it was created with is still called). |
| `void BindNumberInput(IUINumberInput input, IUISignal signal)`                                                                                              | Two-way: the input shows the signal's `Number` and writes it when edited.                             |
| `void BindCheckbox(IUICheckbox input, IUISignal signal)`                                                                                                 | Two-way: the checkbox shows the signal's `Flag` and writes it when toggled.                           |
| `void BindSlider(IUISlider input, IUISignal signal)`                                                                                                   | Two-way: the slider shows the signal's `Number` and writes it when moved.                             |
| `void BindDropdown(IUIDropdown input, IUISignal signal)`                                                                                                 | Two-way: the dropdown selects the choice equal to the signal's `Value` and writes it when changed.    |
| `void Unbind(IUIElement element)`                                                                                                                     | Drop every binding on `element` (restoring the original value delegates). Bindings are also dropped when the element leaves its menu. |
| `IUIForm AddForm(IUIContainer parent, string id, object model)`                                                                                       | Generate a two-column form from the public read / write properties of `model` (see [Auto-forms](UI-Framework-CSharp-Guide#auto-forms)). |
| `IUIHud CreateHud(string id)`                                                                                                                         | Create (or replace) a HUD widget: a non-modal overlay drawn during gameplay. Build its tree under `IUIHud.Root`. |
| `IUIHud GetHud(string id)`                                                                                                                            | Look up one of your HUD widgets, or `null`.                                                           |
| `void DestroyHud(string id)`                                                                                                                          | Remove a HUD widget.                                                                                  |
| `void ShowToast(string text)`                                                                                                                         | Show a short notification in the bottom-left corner for 3.5 seconds.                                  |
| `void ShowToast(string text, int durationMs)`                                                                                                         | Show a short notification in the bottom-left corner for `durationMs` milliseconds (non-positive = default). |
| `void ShowToastWithIcon(string text, Texture2D icon, Rectangle? source, int durationMs)`                                                              | Show a notification with an icon (`source` `null` = whole texture).                                   |
| `void ResetPlayerLayout(IUIMenu menu)`                                                                                                                | Forget the player's saved position / size / collapsed state for `menu` and restore the values you set. |

Item images:

| Member | Description |
|--------|-------------|
| `IUIItemImage AddItemImage(IUIContainer parent, string id, Func<Item> item, float scale)` | An item instance drawn with the game's `drawInMenu`, so flavored goods (wine, jelly, pickles) keep their color tint. `item` is read every frame; null draws nothing. 16 x 16 at scale 1. |
| `IUITooltip.ItemInstance(Func<Item> item)` | Tooltip row with an item instance's sprite (tint kept) and display name, e.g. "Starfruit Wine". |

The C# bridge of data UIs (see [C# bridge and hybrid mods](UI-Framework-Content-Pack-Guide#c-bridge-and-hybrid-mods)):

| Member | Description |
|--------|-------------|
| `bool RunAction(string action)` | Run one trigger action (vanilla, `6135.UIFramework_*`, another mod's, or `@owner/command args`) in your mod's scope; false (logged) when it failed. |
| `void ImportData(string json)` | Import data UIs (`Menus`, `Huds`, `Sprites`, `Owner`) as the base layer of the data assets; keys without an owner get your mod id. Adds / replaces entries. The menus are built before it returns, so `GetMenu` / `BindToggleHotkey` work on the next line. |
| `void ImportDataFile(string path, bool watch)` | Import a JSON file by full path (`Path.Combine(helper.DirectoryPath, "assets/ui.json")`); with `watch` it is re-imported when saved and open menus rebuild in place. |
| `void RegisterCommand(string name, Action<IUIDataCall> run)` | A command data runs with `@ModId/name args` or `6135.UIFramework_Invoke ModId/name`. Any data can call it with any arguments, so validate `Args`. |
| `void UnregisterCommand(string name)` | Remove a command. |
| `void RegisterFunction(string name, Func<string[], string> function)` | A function expressions call as `@ModId/name(...)`. Registering (or registering again) invalidates every cached data value. |
| `IUIDataSource DefineDataSource(string name)` | A C# row source (`hook:ModId/name`): set `Count`, `Text`, `Number`, `Item`; call `Refresh()` when rows change. |
| `void ExposeSignal(string name, IUISignal signal)` / `void ExposeComputed(string name, IUIComputed computed)` | Read-only values `@ModId/name`; data refreshes when they change. |
| `void ExposeModel(string name, object model)` | A plain object read (and bound, and edited by a `Form`) by reflection: `model.name.Path` / `model[ModId/name].Path`. One object serves every split-screen player. Null removes it. |
| `void ExposeModelSource(string name, Func<object> model)` | Like `ExposeModel`, but `model` is called at every read, so each split-screen player can see their own object (`() => settings.Value` over a `PerScreen<T>`). A `Form` edits the object returned when it was built. Null removes it. |
| `void ExposeRows(string name, Func<object[]> rows)` | A list of plain objects as a row source (`hook:ModId/name`, cells read `row.Member`); read on the screen that shows the rows, so return the current player's rows. |
| `void RegisterDrawHook(string name, Action<SpriteBatch, Rectangle, IUIDataCall> draw)` | Custom drawing for data elements' `DrawExtra` / `DrawOverlay`. |
| `IUISignal DataState(string key)` | A live signal view of a data state value (`session.x`, `config.x`, `menu[owner/menu].x`...) on the current screen. |

`IUIDataCall`: `Name`, `Args`, `OwnerModId`, `Menu`, `Element`, `Row`, `RowIndex`, `Evaluate(expression)`,
`GetState(key)`, `SetState(key, value)`. `IUIDataSource`: `Name`, `Count`, `Text` (`(row, field) → text`, null =
unknown field), `Number` (`(row, field) → number`, used when `Text` is unset or gives null), `Item`, `Refresh()`.

`IUIItemImage` adds `Item` (`Func<Item>`), `Scale`, `Stack` (`UIItemStack.Hide` / `Quality` / `NumberAndQuality`),
`DrawShadow`, `Alpha` and `Tint` to the usual `IUIElement` members (overlays are hidden below 32 px, scale 2). With an explicit width / height the item is
drawn as a square fitting the bounds.

Argument checks: ids must be non-empty; `parent` must be a container created by the framework and must belong to
one of *your* menus (adding to another mod's menu throws `InvalidOperationException`, unless you are a slot
contributor adding to the container you were handed, a registered decorator adding outside a sealed subtree, or the
defining mod of a composite adding to or removing from its host); `itemCount`, `buildRow`, `choices`, `onPressed`, `rowCount`,
`model`, `compute`, the `build` callbacks of `ContributeTo` / `DefineComposite` / `AddCustom`, the bound elements and
sources of `Bind*` and custom `implementation` must not be `null` (`OnScreenBuilt` accepts `null` to remove a
decorator).
