# Building from Source

All C# mods live in one solution, `Stardew Mods.sln`, and build with
[Pathoschild.Stardew.ModBuildConfig](https://github.com/Pathoschild/SMAPI/blob/develop/docs/technical/mod-package.md).
The Content Patcher packs have small project files too, so building copies them into your game like the C# mods.

## Requirements

- .NET 6 SDK.
- Stardew Valley 1.6 with SMAPI installed.
- The environment variable **`STARDEW_GAME_DIR`** set to the game folder (the one containing `Stardew Valley.dll` and
  `Mods/`). Every project reads it as `<GamePath>`; without it the game and SMAPI references cannot be resolved and the
  build fails. CI needs it too.

## Build

```sh
dotnet build ProfitCalculator/ProfitCalculator.csproj -c Release
dotnet build StardewUIFramework/UIFramework.csproj -c Release
dotnet build UIFrameworkExample/UIFrameworkExample.csproj -c Release
```

Or open `Stardew Mods.sln` in Visual Studio / Rider and build from there.

ModBuildConfig handles the rest: after every build it copies the mod into `<game>/Mods/<mod folder>` so you can test
immediately, and drops a release zip (`<mod name> <version>.zip`) into the project's build output folder.

> **Tip:** while the game is running it locks the mod's DLL, so the copy into `Mods` fails. Close the game first, or
> build with `-p:EnableModDeploy=false -p:EnableModZip=false` to only compile.

## Tests

UI Framework has a headless xUnit suite (see [Headless testing](UI-Framework-CSharp-Guide#headless-testing)):

```sh
dotnet test StardewUIFramework.Tests -p:EnableModDeploy=false -p:EnableModZip=false
```

## The UI Framework's API file

`UIFrameworkExample` deliberately has **no** `ProjectReference` to the framework: it compiles against its own copy of
`Api/IStardewUIApi.cs`, exactly like a third-party mod, which keeps the proxy path honest. When the framework's
`Api/Public/IStardewUIApi.cs` changes, copy it to `UIFrameworkExample/Api/IStardewUIApi.cs` and
`ProfitCalculator/apis/IStardewUIApi.cs` (keep that copy's `#pragma` line).

## Generating the API reference

`StardewUIFramework/Doxyfile` documents the public API file from its XML comments:

```sh
cd StardewUIFramework
doxygen Doxyfile
```

The HTML lands in `StardewUIFramework/docs/api/html` (ignored by git). Paths in the Doxyfile are relative to the
working directory, so run it from `StardewUIFramework/`.

## Repository layout

| Folder | Contents |
|--------|----------|
| `ProfitCalculator/` | [Profit Calculator](Profit-Calculator): `main/` (calculator, accessors, builders, models), `main/ui/` (the C# side of the data screens), `assets/ui.json` (the screens), `apis/` (API copies). |
| `StardewUIFramework/` | [UI Framework](UI-Framework), see below. |
| `StardewUIFramework.Tests/` | xUnit tests: `Testing/` is the headless harness (`TestHost`, `InputDriver`, `TreeSnapshot`, `FakeTextMeasurer`, `GameAssemblies`), `Tests/` covers layout, routing, inputs, scrolling / lists and the developer tools. |
| `UIFrameworkExample/` | The example C# mod (`ModEntry.cs`, `DemoSettings.cs`, `FrameBox.cs`, `VolumeGauge.cs`) with its own copy of the API file. |
| `[CP] UI Framework Example/` | The example Content Patcher pack (see [UI Framework Examples](UI-Framework-Examples)). |
| `[CP] Various Coal Ores + Extras/`, `[CP] Pizza Nodes/`, `[CP] Sweet Mines/`, `Adjustable Fertilizer/` | The Content Patcher packs. |

Inside `StardewUIFramework/`:

| Path | Contents |
|------|----------|
| `Api/Public/IStardewUIApi.cs` | The public API (the file consumers copy). |
| `Api/` | Per-consumer facade (`StardewUIApi`) and the menu options bag. |
| `Core/` | Element tree, layout engine, focus manager, overlay layer, event router, sealing rules, signals and bindings, auto-forms, rich tooltip model, HUD model, accessibility, tree dump and exporters, perf counters. |
| `Components/` | Built-in elements (Label, Button, TextInput, NumberInput, Checkbox, Dropdown, Slider, Image, ItemImage, Spacer, Stack, Grid, Panel, Canvas, ScrollView, ListView, Slot, Composite, DataGrid, custom adapters). |
| `Hosting/` | `MenuHost : IClickableMenu`, hotkeys, menu / composite / extension / hook registries, HUD service, toasts, player layout, inspector, debug console. |
| `Rendering/` | Drawing helpers, themes, texture cache, rich text, tooltip renderer, pseudo-localizer, inspector renderer. |
| `Data/` | Data-driven UIs: `Model/` (JSON definitions), `Loading/` (asset reading, validation, schema), `Expressions/` (lexer, parser, evaluator, functions), `State/` (state store, scope roots, `config.*`), `Building/` (menu / HUD / collection / form / tooltip / composite / contribution builders), `Actions/` (trigger actions, queries, tokens, tile actions), `Bridge/` (C# hooks, models, imports). |
| `Integrations/` | Generic Mod Config Menu, Stardew Access and Content Patcher API copies. |
| `assets/` | The small text box texture and the default themes (`themes.json`). |
| `i18n/` | Translations: config labels, form buttons, screen reader phrases. |
