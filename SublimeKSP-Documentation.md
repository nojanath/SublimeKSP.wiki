# Introduction

SublimeKSP is a plugin for Sublime Text 3 and 4, developed by [Nils Liberg](http://nilsliberg.se/ksp/) and [other contributors](https://github.com/nojanath/SublimeKSP/graphs/contributors) which makes working with Kontakt scripts much easier. It includes various KSP syntax extensions, as well as a transpiler to translate those extensions into valid KSP code. This fork was created to keep the plugin up-to-date with the latest versions of Kontakt and allow community contributions that enhance the plugin.

# Basic usage

Although it is possible to use just the standard editing facilities of Sublime Text and copy-paste the code to Kontakt, it is also possible to compile your scripts in the editor by pressing F5. By doing so you can check for errors (activate the `Extra Syntax Checks` option for even more elaborate error checking) and you can use an extended script language syntax which makes it easier to write and maintain scripts.

You can switch to KSP syntax highlighting by typing <kbd>Cmd</kbd><kbd>Shift</kbd><kbd>P</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>P</kbd> (Windows),
followed by "KSP" and <kbd>Enter</kbd>. Alternatively, you can use the drop-down menu in the bottom right of Sublime Text's status bar.

Files with `.ksp` extension will load with KSP syntax highlighting automatically enabled. Files with `.txt` extension  will do the same if the plugin succeeds at identifying it as a valid KSP script. Please note that the detection takes place as soon as you open a file - not when you save it!

When you open a file, the plugin will examine the end-of-line characters and automatically normalize them if line endings were incorrect previously. It will not automatically save changes in this case, so if a newly opened file looks as if it has been modified, it's because of this type of automatic EOL normalization.

KSP-related actions and options are found in `Tools > SublimeKSP` menu, which will be displayed only when a valid KSP file is focused in Sublime Text. You can also use Sublime Text's Command Palette and search for `KSP`.

Here are some quick tips to get acquainted with the basic workflow in Sublime Text:

- Hit <kbd>Tab</kbd> to autocomplete the current variable or function name, or insert a snippet. Hit <kbd>Cmd</kbd><kbd>Space</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>Space</kbd> (Windows) to show the autocomplete menu.

- Hit <kbd>Cmd</kbd><kbd>R</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>R</kbd> (Windows) in order to show an overview of the functions, families, callbacks and sections. Start typing the name and press <kbd>Enter</kbd> to jump to the selected entity.

- Hit <kbd>Cmd</kbd><kbd>K</kbd> (macOS) and/or <kbd>F5</kbd> on Windows in order to compile your script. The `save_compiled_source` pragma directive also accepts relative paths, which might be useful to know.