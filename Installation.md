## Requirements

IMGUI Translation Loader depends on the following programs/tools:

* Sybaris 15117+ ([**Seesawiki**](http://seesaawiki.jp/cm3d2-mod/d/%a5%d7%a5%e9%a5%b0%a5%a4%a5%f3/%a4%b7%a4%d0%a4%ea%a4%b9))
* Cecil.Inject 1.2.6+ ([**GitHub**](https://github.com/denikson/Mono.Cecil.Inject/releases))

For Sybaris version, the [Sybaris AIO](https://pastebin.com/va3qWhaQ) is recommended.

## Getting IMGUI Translation Loader

You can get the IMGUI Translation Loader using one of the following options:

* Download the latest available build from [releases](https://github.com/denikson/IMGUITranslationLoader/releases)
* Build the plug-in from latest source (more information to come)

## Installation (Sybaris)

Sybaris build of IMGUI Translation Loader contains the following DLLs:

* `IMGUITranslationLoader.Managed.dll`
* `IMGUITranslationLoader.Sybaris.Patcher.dll`

#### Sybaris 1.0

To install, do the following:

1. Put `IMGUITranslationLoader.Managed.dll` to `<CM3D2 root>\Sybaris\Loader`
2. Put `IMGUITranslationLoader.Sybaris.Patcher.dll` to `<CM3D2 root>\Sybaris\Loader`

#### Sybaris 2.0

To install, do the following:

1. Put `IMGUITranslationLoader.Managed.dll` to `<CM3D2 root>\Sybaris`
2. Put `IMGUITranslationLoader.Sybaris.Patcher.dll` to `<CM3D2 root>\Sybaris`

Here `<CM3D2 root>` is the folder where `CM3D2.exe` is located.

## What now?

After you have placed the assemblies accordingly, run the game.
Next, consider [configuring](Configuration) the plug-in and [installing translations](Translations).