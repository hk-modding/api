# Upgrading a mod to 1.5.12620 (Unity 6)

Hollow Knight 1.5.12620 moves the game to Unity 6. Team Cherry reorganised the
managed assemblies and replaced a few APIs, and the modding API had to follow.
Three changes break mods built for 1.5.78.11833 (API 77). All three are compile
time problems, so the fix is always the same: change the source and rebuild
against API 78. The API cannot bridge them for an already compiled mod, because
each one is either a moved namespace or a removed type.

> [!Note]
> API 78 for 1.5.12620 was published as a pre-release, and the installer still
> offers API 77. If the API in your `Managed` folder is older, download the
> 1.5.12620-78 zip for your platform from the
> [releases page](https://github.com/hk-modding/api/releases) and unpack it into
> `hollow_knight_Data/Managed`. At startup the log reports which API is loaded,
> for example `Modding API: 1.5.12620.0-78`.

## Check whether your mod is affected

Search your source for `Language.Language`, `On.Language`, `TMPro`,
`FastReflectionDelegate` and `GetFastDelegate`. A mod that only uses the API
itself (`Mod`, `ModHooks`, `Menu`, preloads) and vanilla types usually needs no
changes at all.

## 1. `Language.Language` moved to `TeamCherry.Localization`

Unity 6 splits the language system out of `Assembly-CSharp` into a new
`TeamCherry.Localization` assembly, and the namespace changes with it. A mod
compiled against the old API still asks for `[Assembly-CSharp]Language.Language`,
which no longer exists, so it fails while loading:

```
System.TypeLoadException: Could not load type ... 'On.Language.Language' from typeref
(expected class 'On.Language.Language' in assembly 'MMHOOK_Assembly-CSharp')
```

A type forwarder cannot help here. Forwarding keeps the full type name, and the
namespace is part of that name, so the mod has to be recompiled.

Before:

```cs
using Language;

string text = Language.Language.Get("BENCHWARP", "Mods");
LanguageCode code = Language.Language.CurrentLanguage();
```

After:

```cs
using TeamCherry.Localization;

string text = Language.Get("BENCHWARP", "Mods");
LanguageCode code = Language.CurrentLanguage();
```

Or with the type spelled out, `TeamCherry.Localization.Language.Get(...)`.

Hooks move with the type. Before:

```cs
On.Language.Language.DoSwitch += OnSwitchLanguage;
```

After:

```cs
On.TeamCherry.Localization.Language.DoSwitch += OnSwitchLanguage;
```

with the handler taking the new `orig_` delegate and the new enum:

```cs
private static void OnSwitchLanguage(
    On.TeamCherry.Localization.Language.orig_DoSwitch orig,
    TeamCherry.Localization.LanguageCode code)
{
    orig(code);

    // your own language dependent work goes here
}
```

Add both new assemblies to your project. The API installs them into `Managed`
next to the ones you already reference:

```xml
<Reference Include="TeamCherry.Localization">
  <HintPath>$(HollowKnightRefs)\TeamCherry.Localization.dll</HintPath>
</Reference>
<Reference Include="MMHOOK_TeamCherry.Localization">
  <HintPath>$(HollowKnightRefs)\MMHOOK_TeamCherry.Localization.dll</HintPath>
</Reference>
```

These are the members `TeamCherry.Localization.Language` provides, so the calls
you already make have a direct replacement:

| Member | Signature |
| --- | --- |
| `Get` | `string Get(string key)` |
| `Get` | `string Get(string key, string sheetTitle)` |
| `GetInternal` | `string GetInternal(string key, string sheetTitle)` |
| `CurrentLanguage` | `LanguageCode CurrentLanguage()` |
| `SwitchLanguage` | `bool SwitchLanguage(string langCode)` |
| `SwitchLanguage` | `bool SwitchLanguage(LanguageCode code)` |
| `DoSwitch` | `void DoSwitch(LanguageCode code)` |
| `LoadLanguage` | `void LoadLanguage()` |
| `RestoreLanguageSelection` | `string RestoreLanguageSelection()` |
| `LoadAvailableLanguages` | `void LoadAvailableLanguages()` |
| `GetLanguages` | `string[] GetLanguages()` |
| `GetSheets` | `IEnumerable<string> GetSheets()` |
| `GetKeys` | `IEnumerable<string> GetKeys(string sheetTitle)` |
| `Has` | `bool Has(string key)` |
| `Has` | `bool Has(string key, string sheet)` |
| `HasSheet` | `bool HasSheet(string sheet)` |
| `GetAsset` | `Object GetAsset(string name)` |
| `HasLanguageFile` | `bool HasLanguageFile(string fileName, string sheetTitle)` |
| `GetLanguageFileContents` | `string GetLanguageFileContents(string fileName)` |
| `LanguageNameToCode` | `LanguageCode LanguageNameToCode(SystemLanguage name)` |

`LanguageCode` is now `TeamCherry.Localization.LanguageCode`. The language codes
keep the short names (`EN`, `FR`, `DE` and so on), so code that parses or
formats the enum by name still works. Code that hands a `LanguageCode` to an API
method keeps working too, as long as both sides are compiled against the same
type.

The localisation hook itself is unchanged: `ModHooks.LanguageGetHook` still
fires for `Language.Get(key, sheet)`.

## 2. `TMPro` is now `TMProOld`

The TextMeshPro types that used to sit in the `TMPro` namespace inside
`Assembly-CSharp` are now in the `TMProOld` namespace inside the same assembly.
The UI types are still there, as `TMProOld.TextMeshProUGUI`,
`TMProOld.TMP_InputField`, `TMProOld.TMP_SubMeshUI` and so on.

This is a rename inside one assembly, and type forwarding only works across
assemblies, so again there is no shim and the mod has to be recompiled.

Before:

```cs
using TMPro;

TextMeshProUGUI label = go.GetComponent<TextMeshProUGUI>();
```

After:

```cs
using TMProOld;

TextMeshProUGUI label = go.GetComponent<TextMeshProUGUI>();
```

Hooks follow the same rule: `On.TMProOld.TextMeshProUGUI.<method>`.

## 3. `MonoMod.Utils.FastReflectionDelegate` was removed

MonoMod 25 removed `FastReflectionDelegate` and the `GetFastDelegate()`
extension. API 78 ships MonoMod.Utils 25.0.14.0, so a mod that builds fast
delegates fails while it is being constructed ("Failed to call constructor!")
with:

```
Could not resolve type of field ... expected class 'MonoMod.Utils.FastReflectionDelegate'
in assembly 'MonoMod.Utils, Version=21.4.29.1'
```

The replacement is `MonoMod.Utils.FastReflectionHelper.FastInvoker` with the
`GetFastInvoker()` extension. It has the same calling shape, so the places you
invoke the delegate do not change.

Before:

```cs
using MonoMod.Utils;

private static readonly FastReflectionDelegate SetState =
    typeof(HeroController)
        .GetMethod("SetState", BindingFlags.Instance | BindingFlags.NonPublic)
        .GetFastDelegate();

// ...
SetState.Invoke(hero, new object[] { state });
```

After:

```cs
using MonoMod.Utils;

private static readonly FastReflectionHelper.FastInvoker SetState =
    typeof(HeroController)
        .GetMethod("SetState", BindingFlags.Instance | BindingFlags.NonPublic)
        .GetFastInvoker();

// ...
SetState.Invoke(hero, new object[] { state });
```

`FastInvoker` is `object Invoke(object target, params object[] args)`, which
matches how the old delegate was called. If you used other MonoMod.Utils helpers
that disappeared in 25, the API's own
[`ReflectionHelper`](https://github.com/hk-modding/api/blob/master/Assembly-CSharp/ReflectionHelper.cs)
shows the ported version.

## Supporting both game versions

If one source tree still has to build for 1.5.78.11833 and for 1.5.12620, put
the differences behind a compilation symbol and choose it in the project file.
SFCore does this with a symbol named `OLD_HK_VERSION_HAVE_FALSE_WHEN_MAPI_UPDATED`,
defined while it builds against the old game and deleted once it moves over.

```xml
<PropertyGroup>
  <DefineConstants>$(DefineConstants);OLD_HK_VERSION_HAVE_FALSE_WHEN_MAPI_UPDATED</DefineConstants>
</PropertyGroup>
```

```cs
#if OLD_HK_VERSION_HAVE_FALSE_WHEN_MAPI_UPDATED
using TMPro;
#else
using TMProOld;
#endif
```

The same pattern covers behaviour, not only `using` directives. Here a hook
target moved, so each build hooks the one it has:

```cs
#if OLD_HK_VERSION_HAVE_FALSE_WHEN_MAPI_UPDATED
        On.UIManager.RefreshAchievementsList += OnRefreshAchievementsList;
#else
        On.MenuAchievementsList.PreInit += OnMenuAchievementsListPreInit;
#endif
```

Two game versions means two builds, and the symbol decides which one you
produce. Delete the symbol and the branches once the old version is dropped.

## Verifying the rebuild

1. Put API 78 in `Managed` and the rebuilt DLL in `Mods`.
2. Start the game and check the log reports `Modding API: 1.5.12620.0-78`.
3. Watch `ModLog.txt`, which sits in the saves folder. See [Logging](logs.md)
   for the path on each platform.
4. A mod that fails to load shows up as `[ERROR]:[API] - Failed to load Mod '<name>'`
   followed by the exception. A `TypeLoadException` naming a type means
   something still points at an old location. A `MissingMethodException` means
   the member changed shape rather than moving.
5. Open the mod's menu if it has one. Menus built with Satchel or BetterMenus
   pull localised strings while they are built, so they are a good smoke test
   for the language changes.

## Known noise

- `[WARN]:[API] - Unable to load UnitySceneRepacker, falling back to full scene loads.`
  is expected on 1.5.12620 and does not mean your mod is broken.
- On Apple Silicon, a build of the earlier Unity 6 branch failed at runtime with
  `System.Exception: mprotect returned EACCES` from MonoMod's detours, and
  running the game as x86_64 avoided it. The pre-release moved to MonoMod 25,
  which may have addressed it, so re-test on 78 before treating it as a bug.

If a breakage is not covered here, open an issue on the
[API repository](https://github.com/hk-modding/api/issues) with the log lines
and the mod version.
