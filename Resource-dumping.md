IMGUI Translation Loader allows to save untranslated strings so they can be translated.

Resource dumping is enabled with [`Dump`](Configuration#dump) configuration option.

When dumping is enabled, the plug-in will save all its dumped strings into `<game folder>/IMGUITranslationLoader/IMGUITranslationDumps` folder.

> **NOTE:** Dumping will fail if the folder is read-only!

The plug-in will dump strings by assembly. That is, for each assembly the GUI was created in, IMGUI Translation Loader will create a separate file with the name of the assembly. The structure of the file itself is valid: you can place the dumped file as-is int `IMGUIStrings` folder, and it will work right away.

In addition, if the `IMGUITranslationDumps` contains any previous dumps, they are automatically loaded into memory. In that case IMGUI Translation Loader will not dump the string if it is already present in the file. You can use this to find translations for the updated versions of the same plug-in.

> **NOTE:** This duplicate-proofing will not work if the files in `IMGUITranslationDumps` are read-only!