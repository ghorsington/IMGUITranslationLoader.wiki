The main purpose of IMGUI Translation Loader is to replace strings in the IMGUI used in the external plugins. 

## Installing translations

By default, IMGUI Transltation Loader does not come with any translations.
To install the translation, do the following:

1. Obtain the translation file. The translation file is a text file with the same name as the plug-in that should be translated. For instance, CM3D2.MultipleMaids.Plugins should have a translation file named `cm3d2.multiplemaids.plugins.txt`. **The letter casing does not matter**.
2. Put the translation file into `<game folder>/IMGUITranslationLoader/IMGUIStrings` folder. If the folder does not yet exist, create it. **Make sure the folder is readable by the normal user (not admin only)!**
3. Make sure [`Load`](Configuration#load) configuration option is set to `True`.
4. Run the game.

## Reloading translation files in-game

This plug-in allows to reload translation files while being in-game. While playing, press **NumpadEtner** to reload the configuration file and all translation files. 
However, by default **immediate string reloading is disabled**. If you are a translator, you will most likely want to enable it with [`EnableStringReload`](Configuration#enablestringreload) option.

Note another caveat: IMGUI Translation Loader does not keep track of GUI objects that are visible. Reloading the translations may not have an immediate effect.