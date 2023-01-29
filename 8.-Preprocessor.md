Before the file is compiled Clue analyzes the source code (checks if comments and strings have an end, checks if all characters are valid, etc) using its preprocessor.  

# Directives
This preprocessor can be controlled with directives to modify the source code before it is compiled:

## `@ifos <target_os> { ... }`
If the OS from where the code is being compiled matches `target_os` (case sensitive, it must be all lowercase) the code block will be kept, otherwise it will be discarded.

This directive can be used when the source uses code that is platform dependent.

## `@ifdef <env_var> { ... }`
If `env_var` matches the name of any environment variable, the code block will be kept, otherwise it will be discarded.

With this environment variables can be used as custom flags for the source, to define these variables simply add `NAME="..."` to the command.  
Example: `STR="This is a string" clue main.clue`

## `@ifcmp <env_var> ==/!= <compared> { ... }`
If `env_var` is equal (or not equal, based on what operation is used) to `compared` the code block will be kept, otherwise it will be discarded.

## `@if <condition> { ... }`
A more general directive for more complex checks, condition has to be a call to any of these 6 functions:
* `all(<cond1>, <cond2>, ...)`: If every condition passed is true, this will also return true, otherwise it will return false.
* `any(<cond1>, <cond2>, ...)`: If at least one condition passed is true, this will also return true, otherwise it will return false.
* `os(<target_os>)`: The same as `@ifos`.
* `def(<env_var>)`: The same as `@ifdef`.
* `cmp(<env_var> ==/!= <compared>)`: The same as `@ifcmp`.
* `not(<condition>)`: Returns the opposite of the result of `condition`.

Example:
```
@if any(not(def(A)), all(def(B), def(C))) {
    foo()
}
```
If either A is not defined or both B and C are defined then `foo()` will be kept, otherwise it will be discarded.

## `@else { ... }`
If the previous "if" directive (`@if`, `@ifdef`, etc) discarded its block (so if its condition returned false), the code block will be kept, otherwise it will be discarded.

## `@else_<if_name> <...> { ... }`
Merges `@else` and `@<if_name>` into a directive that does both at once, `<if_name>` has to be one of the "if" directives "if" (`@if`, `@ifos`, etc)

## `@define <name> <value>`
Defines a preprocessor constant variable that can be used anywhere else in the code. 
These variables only exist when preprocessing:
```
@define FOO 10
assert($FOO == 10)
print(FOO)
```
The above will be compiled into:
```lua
assert(10==10);
print(FOO);
```

## `@macro <name>(<arg1>, <arg2>, ...) { ... }`
Defines a preprocessor macro that can be called anywhere else in the code.  
The arguments that are passed to it are treated as constant variables like the ones defined with `@define`.  
You can think of macros as functions that are called at compile time that return code:
```
@macro mul(x, y) {
    $x * $y
}

@macro double(x) {
    $mul!($x, 2)
}

print($double!(4))
```
The above will be compiled into:
```lua
print(4*2);
```

If `@define` or `@macro` are used inside a macro, the resulting variables will be only usable inside of it.

### Macros with variable amount of arguments
If the last (or only) argument name in the macro definition is `...`, it will be able to accept any amount of arguments:
```
@macro sum(...) {
    local a = 0
    ${a += $vararg}
}

$sum!(2, 4, 3, 5)
```
The above will be compiled into:
```lua
local a = 0;
a = a + 2;
a = a + 4;
a = a + 3;
a = a + 5;
```

## `@error <msg>`
Once the preprocessor reads this directive it will halt and return an error (with `<msg>` as the error message), terminating the program.

This directive should only be used inside an "if" directive (`@if`, `@ifcmp`, etc), as otherwise Clue will always error.

## `@print <msg>`
Works similarly to `@error`, but instead of erroring and terminating the program it simply prints `<msg>` and resumes normally.

# Preprocessor variables
These are mostly defined with other directives (`@define` and `@macro`) and only exist during preprocessing.
To use them `$` must be used:

## `$<name>`
Returns the value of the constant (defined with `@define`) named `<name>`.

## `$<env_var>`
Returns the value of the environment variable named `<env_var>` inside a string.

**Note:** if both a constant and env variable share the same name, the env variable will be used.

## `$<macro_name>!(<arg1>, <arg2>, ...)`
Calls the macro named `<macro_name>` with the given arguments (can be any sort of code or text).

**Note:** if `<macro_name>` is actually the name of a constant, it will assume `!(...)` is part of the source and *not* error.