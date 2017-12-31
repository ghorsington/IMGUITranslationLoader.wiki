IMGUI Translation Loader is configured using INI configuration file provided by UnityInjector.

## Configuration file location

The configuration file is located in `UnityInjector\Config\IMGUITranslationLoader.ini`. If the file does not exist, run the game once. This will create a default configuration file.

## Available configuration options

## `Config` section

### `Load`
**(Default: `True`)**

Specifies, whether the strings are reloaded. Can be either `True` or `False`.

***

### `EnableLogging`
**(Default: `True`)**

Specifies, whether plug-in log messages should be output to the console. Can be either `True` or `False`.
Use this to verify that IMGUI Translation Loader detects the strings it should translate.

Note that in the normal release IMGUI Translation Loader does not output information about strings that are being translated! To get that information, you must use the DEBUG build of this plug-in.

***

### `Dump`
**(Default: `False`)**

Specifies, whether IMGUI Translation Loader should dump strings it failed to translate. Can be either `True` or `False`.
Plase read about [Resource dumping](Resource-dumping) before using this option.

***

### `EnableStringReload`
**(Default: `False`)**

An optimization flag to prevent re-translating translated text.

If set to `True`, every time the plug-in will encounter a string that has been previously translated, the plug-in will reverse the translation before translating the same string again. This is useful if the translation files are [reloaded in-game](Translations#reloading-translation-files-in-game), as this will update all visible string translations right away.

If set to `False`, the plug-in will not re-translate strings, but reloading translation files will not update visible string translations until the in-game scene is reloaded manually.