## Q: Why is translation so slow?

**A:** Translating IMGUI is no easy task: the GUI is being redrawn on every tick, which makes retranslation quite costly.
Thus plug-in attempts to fix the problem by caching already translated strings and bailing out of the translation as soon as possible. This doesn't always work, which causes lag.

The best solution is to either (1) attempt to fix the translations by minifying and simplifying the translation file or (2) not using this plug-in.

## Q: Why the translations don't change even though I edited the translation file.

**A:** Is the name of the translation file the same as the plug-in assembly that you are attempting to translate?
**Do you use an original plug-in, or an already-translated DLL?** 
IMGUI Translation Loader only works with original, untranslated assemblies.

## Q: None of my questions were answered!

**A:** That's not a question, you doughnut! But if you do have a question, feel free to create an [issue](Contributing#issues)!