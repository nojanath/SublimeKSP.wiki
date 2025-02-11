# Introduction

SublimeKSP is a plugin for Sublime Text 3 and 4, developed by [Nils Liberg](http://nilsliberg.se/ksp/) and [other contributors](https://github.com/nojanath/SublimeKSP/graphs/contributors) which makes working with Kontakt scripts much easier. It includes various KSP syntax extensions, as well as a transpiler to translate those extensions into valid KSP code. This fork was created to keep the plugin up-to-date with the latest versions of Kontakt and allow community contributions that enhance the plugin.

# Basic Usage

Although it is possible to use just the standard editing facilities of Sublime Text and copy-paste the code to Kontakt, it is also possible to compile your scripts by pressing <kbd>Cmd</kbd><kbd>K</kbd> (macOS) and/or <kbd>F5</kbd> on Windows. By doing so you can check for errors (activate the `Extra Syntax Checks` option for even more elaborate error checking) and you can use an extended script language syntax which makes it easier to write and maintain scripts.

You can switch to KSP syntax highlighting by pressing <kbd>Cmd</kbd><kbd>Shift</kbd><kbd>P</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>Shift</kbd><kbd>P</kbd> (Windows),
followed by "KSP" and confirming with <kbd>Enter</kbd>. Alternatively, you can use the drop-down menu in the bottom right of Sublime Text's status bar.

Files with `.ksp` extension will load with KSP syntax highlighting automatically enabled. Files with `.txt` extension  will do the same if the plugin succeeds at identifying it as a valid KSP script. Please note that the detection takes place as soon as you open a file - not when you save it!

When you open a file, the plugin will examine the end-of-line characters and automatically normalize them if line endings were incorrect previously. It will not automatically save changes in this case, so if a newly opened file looks as if it has been modified, it's because of this type of automatic EOL normalization.

KSP-related actions and options are found in `Tools > SublimeKSP` menu, which will be displayed only when a valid KSP file is focused in Sublime Text. You can also use Sublime Text's Command Palette and search for `KSP`.

Here are some quick tips to get acquainted with the basic workflow in Sublime Text:

- Press <kbd>Tab</kbd> to autocomplete the current variable or function name, or insert a snippet. Press <kbd>Cmd</kbd><kbd>Space</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>Space</kbd> (Windows) to show the autocomplete menu.

- Press <kbd>Cmd</kbd><kbd>R</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>R</kbd> (Windows) in order to show an overview of the functions, families, callbacks and sections (this is called a "symbol list" in Sublime Text). Start typing the name and press <kbd>Enter</kbd> to jump to the selected entity.

- Press <kbd>Cmd</kbd><kbd>K</kbd> (macOS) and/or <kbd>F5</kbd> on Windows in order to compile your script. The `save_compiled_source` pragma directive also accepts relative paths, which might be useful to know.

# Extended Script Syntax

The following sections will explain the various extensions to the native KSP syntax that SublimeKSP allows you to use. There is a lot to go through, so without further ado, let's continue!

## Comments

You can now use `//` to start a comment. Unlike the default `{}` comments, these comments always finish at the end of the line they were placed. `{}` comments still work as they used to. Sublime Text's line and block comment keyboard bindings will use the appropriate comment type, as well.

Note that you should **not** use `//` comments within inlined array initializers, since this is not supported by the transpiler! In this case, always use the standard{} comments.

There is also a new variant for block comment, `/* */`, like in C/C++, and for all vintage Pascal afficionados out there, you can also use `(* *)` style block comment, as well!

## User-Defined Code Sections

This is an extension of the standard KSP block comment. If you type a line of code like this (mind the whitespace after opening and before closing parentheses!):

```
{{ THIS IS A CERTAIN CODE SECTION }}
```

SublimeKSP extension will recognize this as a user-defined code section and show it in Sublime Text's symbol list (<kbd>Cmd</kbd><kbd>R</kbd> on macOS or <kbd>Ctrl</kbd><kbd>R</kbd> on Windows) with the name you specified between the double squiggly parentheses.

## Variable Prefixes Are (Mostly) Optional

In standard KSP, it is mandatory to prefix variables with one of the following characters: `$`, `%`, `~`, `?`, `@`, `!` in order to specify their type. With the extended syntax, this is not necessary for integer types (`$`, `%`). For real (`~`, `?`) and string (`@`, `!`) types, prefix is mandatory only on the declaration line. Prefixes can be omitted completely once the variables have been declared (see the last line in the example below).

<table><tr><th>KSP</th><th>SublimeKSP</th></tr><tr><td>

```
declare $x := $a + $b + $c
declare %list[4]
declare @name
@name := "sustains"
```

</td><td>

```
declare x := a + b + c
declare list[4] 
declare @name  
name := 'sustains'
```

</td></tr></table>

## Less Constrained Variable Initialization

You can now always assign a value to a variable on the same line you declare it, whereas before you could only do this with constants and scalar variables initialized with literals or constants.

<table><tr><th>KSP</th><th>SublimeKSP</th></tr>
<tr><td>

```
declare $modID
$modID := find_mod(0, "lfo")
declare @string
@string := "text"
```

</td><td valign="top">

```
declare modID := find_mod(0, "lfo")
declare @string := "text"
```

</td></tr></table>

## String Array Improvements

You can now declare and initialize a string array on the same line, like you would an integer or real array. If you initialize it with one string only, the whole array will contain that same string.

<table><tr><th>KSP</th><th>SublimeKSP</th></tr>
<tr><td>

```
declare $i

declare !textArray[2]
!textArray[0] := "string 1"
!textArray[1] := "string 2"

declare !textArray2[15]

$i := 0
while ($i < num_elements(!textArray2))
    !textArray2[$i] := "initial text"
    inc($i)
end while
```

</td><td valign="top">

```
declare !textArray[2] := ("string 1", "string 2") 
declare !textArray2[15] := ("initial text")
```

</td></tr></table>

## Number Types

SublimeKSP offers the following additional ways to write numbers in hexadecimal and binary formats:

```
declare a
a := 0x77AAFF // assigns 77AAFF, or 7842559 decimal
a := 1100b    // LSB-right, assigns 12 decimal
a := b1100    // LSB-left, assigns 3 decimal
```