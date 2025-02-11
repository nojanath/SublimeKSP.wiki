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

- Press <kbd>Cmd</kbd><kbd>R</kbd> (macOS) or <kbd>Ctrl</kbd><kbd>R</kbd> (Windows) in order to show an overview of the functions, families, callbacks and [sections](#user-defined-code-sections) (this is called a "symbol list" in Sublime Text). Start typing the name and press <kbd>Enter</kbd> to jump to the selected entity.

- Press <kbd>Cmd</kbd><kbd>K</kbd> (macOS) and/or <kbd>F5</kbd> on Windows in order to compile your script. The `save_compiled_source` pragma directive also accepts relative paths, which might be useful to know.


# Extended Script Syntax

The following sections will explain the various extensions to the native KSP syntax that SublimeKSP allows you to use. There is a lot to go through, so without further ado, let's continue!


## Comments

You can now use `//` to start a comment. Unlike the default `{}` comments, these comments always finish at the end of the line they were placed. `{}` comments still work as they used to. Sublime Text's line and block comment keyboard bindings will use the appropriate comment type, as well.

Note that you should **not** use `//` comments within inlined array initializers, since this is not supported by the transpiler! In this case, always use the standard{} comments.

There is also a new variant for block comment, `/* */`, like in C/C++, and for all vintage Pascal afficionados out there, you can also use `(* *)` style block comment, as well!


## User-Defined Code Sections

This is an extension of the standard KSP block comment. If you type a line of code like this (mind the whitespace after opening and before closing parentheses!):

<table><tr><th>&nbsp;<img width="175px">SublimeKSP<img width="175px">&nbsp;</th></tr>
<tr><td>

```
{{ THIS IS A CERTAIN CODE SECTION }}
```

</td></tr></table>

SublimeKSP extension will recognize this as a user-defined code section and show it in Sublime Text's symbol list (<kbd>Cmd</kbd><kbd>R</kbd> on macOS or <kbd>Ctrl</kbd><kbd>R</kbd> on Windows) with the name you specified between the double squiggly parentheses.


## Number Formats

The extended syntax offers the following additional ways to write numbers in hexadecimal and binary formats:

<table><tr><th>&nbsp;<img width="175px">SublimeKSP<img width="175px">&nbsp;</th></tr>
<tr><td>

```
declare a
a := 0x77AAFF // assigns 77AAFF, or 7842559 decimal
a := 1100b    // LSB-right, assigns 12 decimal
a := b1100    // LSB-left, assigns 3 decimal
```

</td></tr></table>


## Optional Parentheses in Control Flow and Loop Statements

In an effort to make the source code slightly more readable, parentheses are optional for `if` and `select` statements and loops.

<table><tr><th>&nbsp;<img width="100px">KSP<img width="100px">&nbsp;</th><th>&nbsp;<img width="100px">SublimeKSP<img width="100px">&nbsp;</th></tr>
<tr><td>

```
while (x <= 10)
    { ... }
end while

if (x = 1)
    { ... }
end if

select (x)
    { ... }
end select
```

</td>
<td valign="top">

```
while x <= 10
    // ...
end while

if x = 1
    // ...
end if

select x
    // ...
end select
```

</td></tr></table>


## `for` Loops

Standard KSP only supports `while` loops, but with the extended syntax you can also use `for` loops.

<table><tr><th>&nbsp;<img width="100px">KSP<img width="100px">&nbsp;</th><th>&nbsp;<img width="100px">SublimeKSP<img width="100px">&nbsp;</th></tr>
<tr><td>

```
$i := 0
while ($i <= 9)
    %list[$i] := 1
    inc($i)
end while
```

</td>
<td valign="top">

```
for i := 0 to 9
    list[i] := 1
end for
```

</td></tr></table>

It is also possible to loop downwards and/or optionally use a certain step size.

<table><tr><th>&nbsp;<img width="100px">KSP<img width="100px">&nbsp;</th><th>&nbsp;<img width="100px">SublimeKSP<img width="100px">&nbsp;</th></tr>
<tr><td>

```
$i := 9
while ($i >= 0)
    %list[$i] := 1
    $i := $i - 2
end while
```

</td>
<td valign="top">

```
for i := 9 downto 0 step 2
    list[i] := 1
end for
```

</td></tr></table>


## `else if`

The extended syntax provides an `else if` construct, since this is lacking in standard KSP.

<table><tr><th>&nbsp;<img width="100px">KSP<img width="100px">&nbsp;</th><th>&nbsp;<img width="100px">SublimeKSP<img width="100px">&nbsp;</th></tr>
<tr><td>

```
if ($x = 1)
    { ... }
else
    if ($y = 1)
        { ... }
    else
        if ($z = 1)
            { ... }
        end if
    end if
end if
```

</td>
<td valign="top">

```
if x = 1
    // ...
else if y = 1  
    // ...
else if z = 1  
    // ...
end if
```

</td></tr></table>

Additionally, `else` keyword can now also be used in `select` statement, acting as a default case (like the `default` keyword in C/C++, for example). Note that for this to work as intended, `else` case needs to be the last one in the `select` statement!

<table><tr><th>&nbsp;<img width="100px">KSP<img width="100px">&nbsp;</th><th>&nbsp;<img width="100px">SublimeKSP<img width="100px">&nbsp;</th></tr>
<tr><td>

```
select ($x)
    case 0
        { ... }
    case 1
        { ... }
    case 080000000h to 07FFFFFFh
        { ... }
end select
```

</td>
<td valign="top">

```
select x
    case 0
        // ...
    case 1
        // ...
    else
        // ...
end select
```

</td></tr></table>


## Variable Prefixes Are (Mostly) Optional

In standard KSP, it is mandatory to prefix variables with one of the following characters: `$`, `%`, `~`, `?`, `@`, `!` in order to specify their type. With the extended syntax, this is not necessary for integer types (`$`, `%`). For real (`~`, `?`) and string (`@`, `!`) types, prefix is mandatory only on the declaration line. Prefixes can be omitted completely once the variables have been declared (see the last line in the example below).

<table><tr><th>&nbsp;<img width="150px">KSP<img width="150px">&nbsp;</th><th>&nbsp;<img width="175px">SublimeKSP<img width="175px">&nbsp;</th></tr>
<tr><td>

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

<table><tr><th>&nbsp;<img width="150px">KSP<img width="150px">&nbsp;</th><th>&nbsp;<img width="175px">SublimeKSP<img width="175px">&nbsp;</th></tr>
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


## Variable Persistence Shorthands

There are three new keywords that can be used when declaring a variable as a handy way of setting the persistence.

The first is `pers` which is the same as writing `make_persistent()` in the next line.
The second is `read` which is the same as writing `make_persistent()` and then `read_persistent_var()` in the following two lines.
The third is `instpers` which is the same as writing `make_instr_persistent()` in the next line.


<table><tr><th>&nbsp;<img width="125px">KSP<img width="125px">&nbsp;</th><th>&nbsp;<img width="125px">SublimeKSP<img width="125px">&nbsp;</th></tr>
<tr><td>

```
declare $var
make_persistent($var)

declare %arr[10]
make_persistent(%arr)

declare ui_switch $sw1
make_persistent($sw1)
read_persistent_var($sw1)

declare $selected_tab
make_instr_persistent($selected_tab)
```

</td><td valign="top">

```
declare pers var
declare pers arr[10]
declare read ui_switch sw1
declare instpers selected_tab
```

</td></tr></table>


## Families

With standard KSP there is no good way to organize variables, so there tends to be a huge list of variable declarations in the `on init` callback, which makes it hard to know what is used where. With the extended syntax you can now declare variables which belong to the same category in a family, and then refer to them by using `family.variable` construct. This will make variable names somewhat longer, but makes it easier to quickly grasp what a variable is used for. In the compiled script, dots are replaced by two underscores.

Note that after the declaration of a variable inside a family you **always** have to use the fully qualified name to refer to it. For example, in the declaration of `keys` array below, one has to use `keyswitch.N` instead of just `N`. It is also possible to nest families

<table><tr><th>&nbsp;<img width="150px">KSP<img width="150px">&nbsp;</th><th>&nbsp;<img width="150px">SublimeKSP<img width="150px">&nbsp;</th></tr>
<tr><td>

```
on init
    { family keyswitch }
    declare const $keyswitch__N := 10
    declare $keyswitch__current

    declare %keyswitch__keys[$keyswitch__N]
end on

on note
    $keyswitch__current := search(%keyswitch__keys, $EVENT_NOTE)
end on
```

</td>
<td valign="top">

```
on init
    family keyswitch
      declare const N := 10

      declare current
      declare keys[keyswitch.N]
    end family
end on

on note
    keyswitch.current := search(keyswitch.keys, EVENT_NOTE)
end on
```

</td></tr></table>


## String Array Improvements

You can now declare and initialize a string array on the same line, like you would an integer or real array. If you initialize it with one string only, the whole array will contain that same string.

<table><tr><th>&nbsp;<img width="150px">KSP<img width="150px">&nbsp;</th><th>&nbsp;<img width="175px">SublimeKSP<img width="175px">&nbsp;</th></tr>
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


## Automatic Array Size

When you declare an array and initialize its elements on the same line, it is now optional to include the array size. You can access the size of the array later in your code with `arrayName.SIZE`.

<table><tr><th>&nbsp;<img width="150px">SublimeKSP<img width="150px">&nbsp;</th></tr>
<tr><td>

```
declare myArray[] := (79, 34, 22, 58)
declare !strings[] := ("foo", "bar")
message(myArray.SIZE)    // message(4)
```

</td></tr></table>


## Constant blocks
You can declare a set of integer constants in a block. This is similar to enums in C/C++, in a way. The value of the constants can optionally be automatic, whereby the first one has a value of 0 and each one declared afterwards is incremented. An integer array with the name of the constant block is also generated, though as usual if you do not use it, the compiler will remove it when `Optimize Compiled Code` option is enabled.

<table><tr><th>SublimeKSP</th></tr>
<tr><td>

```
{{ EXAMPLE 1 }}

const colours
    WHITE := 0xFFFFFF
    BLACK := 0x000000
    RED   := 0xFF0000
    GREEN := 0x00FF00
    BLUE  := 0x0000FF
end const

message(colours.SIZE)    // How many elements are in colours.
message(colours.BLACK)   // message(0)
message(colours[0])      // message(16777215)

{{ EXAMPLE 2 }}

const types
    SEQUENCER    // Auto-generated 0
    LFO          // Auto-generated 1
    GRID         // Auto-generated 2
end const

declare read ui_slider slider(0, types.SIZE - 1)

if slider = types.SEQUENCER
    message(types[slider])
end if
```

</td></tr></table>


## Inlined Functions

In addition to the natively supported user functions that standard KSP supports (we will refer to them as "native functions"), the extended syntax adds support for inlined functions. User-defined functions in standard KSP do not support arguments nor return values, and certain built-in functions like `allow_group()` cannot be used within them. Kontakt also has some restrictions on the order in which functions are declared, but SublimeKSP compiler will automatically reorder the function definitions in the compiled code.

Inlined functions are declared similarily to native functions. However, you can optionally add arguments and a return value. These functions are invoked using essentially the same syntax as for native functions, but without the `call` keyword. If the function has a return value, you can invoke it in any expression, albeit with one limitation: if the body of the function definition consists of more than one line, then that function can only be invoked as the single thing on the right hand side of an assignment, e. g. `y := myfunc(4, x)`. A function with return value and no arguments needs to be invoked like this: `y := myfunc()`. The empty parentheses are needed for syntax colorion, in order to distinguish the function call from an ordinary variable reference.

Note that the very same function definition can be inlined in one place and called as if it were a native function in another place. By deciding whether to use the `call` keyword or not, you decide whether the function should be inlined or outright called. Of course, if the function uses the extended functionality like arguments and return value, and you attempt to call it as if it were a native function, you will get a compilation error.

<table><tr><th>KSP</th><th>SublimeKSP</th></tr>
<tr><td valign="top">

```
on init
    declare $velocity
end on

on note
    $velocity := $EVENT_VELOCITY + random(-10, 10)

    if ($velocity < 1)
        $velocity := 1
    end if

    if ($velocity > 127)
        $velocity := 127
    end if

  change_velo($EVENT_ID, $velocity)
end on
```

</td>
<td valign="top">

```
on init
    declare velocity
end on

on note
    velocity := EVENT_VELOCITY + random(-10, 10)
    limit_range(velocity, 1, 127)
    change_velo(EVENT_ID, velocity)
end on

{ forces value to be between min and max }
function limit_range(value, min, max)      
    if value < min
        value := min
    end if

    if value > max
        value := max
    end if
end function
```

</td></tr></table>