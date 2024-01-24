Welcome to the goi-mods wiki!

# Development

## Prerequisites

From bepinex [docs](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/1_setup.html).

1. Install [.NET 7 SDK x64](https://dotnet.microsoft.com/en-us/download/dotnet/7.0). *There was issue with 8 and the bepinex template [issue](https://github.com/BepInEx/BepInEx.Templates/issues/8).
2. Install templates: `dotnet new install BepInEx.Templates --nuget-source https://nuget.bepinex.dev/v3/index.json`


Making a new plugin: `dotnet new bepinex5plugin -n ModNameHere -T net35 -U 5.5.4`

`-T` is the target dotnet version. `-U` is the game's unity version.

## Make a mod (draft)

1. clone repo
2. create new branch (example: SkipLauncherAndIntro)
3. run `dotnet new bepinex5plugin -n ModNameHere -T net35 -U 5.5.4` with your mod name, usually the same as branch
4. add `<Product>ModNameHere</Product>` right after `<AssemblyName>` in `ModNameHere.csproj`. 
5. build your mod in `plugin.cs`.
6. build mod with `dotnet build`.