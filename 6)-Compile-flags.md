These flags can be toggled when compiling, most of the flags alter the output, but some have different uses

## `--continue`
**Short version: `-c`**
This flag has three mode to choose from:
1. Simple:
    This mode uses the native `continue` keyword and can only be used in implementations which support it
2. Luajit:
    Clue will use `goto continue;` and a `::continue::` label when compiling `continue` keywords instead of assuming the version of Lua you're compiling to has a proper `continue` keyword. This will work with most versions of lua.
3. Moonscript:
    This approach is guaranteed to work with any version of lua although it has a performance impact because it uses a loop.

## `--debugcomments`
**Short version: `-d`**

When this flag is enabled Clue will include debug comments in the output.

This flag is useful for debugging runtime errors in your Clue code as the comments will say where the Clue code that resulted in that output is located:
```
if x {
    local a = 3
}
```
The above will be compiled into:
```lua
if x then
    --1->3
    local a = 3; --2
end
```
`--1->3` means that the code block in the Clue code starts at line 1 and ends at line 3
`--2` means that the variable `a` in the Clue code is defined at line 2


## `--dontsave`
**Short version: `-D`**

When this flag is enabled Clue will still compile the given Clue code, but it will not save it to the output file (which won't even be created).

This flag can be used combined with `--output` to quickly test Clue code without saving it to a file.

## `--help`
**Short version: `-h`**

When this flag is enabled Clue will _not_ start compiling and will instead print a message with general information on how to use Clue.

## `--jitbit`
**Short version: `-j`**

When this flag is enabled Clue will assume the version of Lua you're compiling to is LuaJIT and will use the bit library for bitwise operations.

When enabling this flag you also have to choose the name of the variable that will store the bit library (example: `--jitbit=bit` will name the variable `bit`).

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