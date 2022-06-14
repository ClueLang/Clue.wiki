These flags can be toggled when compiling, most of the flags alter the output, but some have different uses

## `--continue`
**Short version: `-c`**

When this flag is enabled Clue will use `goto continue;` and a `::continue::` label when compiling `continue` keywords instead of assuming the version of Lua you're compiling to has a proper `continue` keyword.

**NOTE:** in Clue 2.2 this flag will be reversed!

## `--dontsave`
**Short version: `-d`**

When this flag is enabled Clue will still compile the given Clue code, but it will not save it to the output file (which won't even be created).

This flag can be used combined with `--output` to quickly test Clue code without saving it to a file.

## `--help`
**Short version: `-h`**

When this flag is enabled Clue will _not_ start compiling and will instead print a message with general information on how to use Clue.

## `--jitbit`
**Short version: `-j`**

When this flag is enabled Clue will assume the version of Lua you're compiling to is LuaJIT and will use the bit library for bitwise operations.

When enabling this flag you also have to choose the name of the variable that will store the bit library (example: `--jitbit=bit` will name the variable `bit`).

## `--nodebugcomments`
**Short version: `-n`**

When this flag is enabled Clue will not include any debug comments in the output.

This flag is useful when you don't need debug comments, for example when showcasing the output.

## `--output`
When this flag is enabled, after compiling a file, Clue will print the output in the console.

This flag can be used combined with `--dontsave` to quickly test Clue code without saving it to a file.

## `--pathiscode`
**Short version: `-p`**

When this flag is enabled Clue will not treat the given path as a path but as Clue code directly.

This can be used to quickly test Clue code.

## `--rawsetglobals`
**Short version: `-r`**

When this flag is enabled Clue will use Lua's `rawset` function when compiling globals

This flag can be helpful when the version of Lua you're compiling to does not allow globals without `rawset.`

## `--struct`
When this flag is enabled Clue will print the syntax structure/tree after parsing the file.

## `--tokens`
When this flag is enabled Clue will print the list of tokens after scanning.

## `--version`
**Short version: `-V`**

When this flag is enabled Clue will _not_ start compiling and will instead print the version of Clue you're using.

## `--license`
**Short version: `-L`**

When this flag is enabled Clue will _not_ start compiling and will instead print Clue's license information.