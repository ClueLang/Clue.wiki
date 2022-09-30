## Defining a macro
Macros in clue are defined using the `macro` keyword:

```
macro mymacro ...macro expansion...
```

## Macros with arguments
Macros can take arguments. These arguments can be accessed in the form of pseudo variables (see [here](https://github.com/ClueLang/Clue/wiki/2\)-Variables#pseudo-variables)):

```
macro add $1+$2
```

All the arguments passed to a macro can be accessed using `$`

## Calling a macro
Macros can be called just like a function with `@` in front. When a macro has no arguments `()` aren't required:

```
macro hello "hello" 
macro add $1+$2

print(@add(1,2)))
print(@hello) // no arguments so no ()
print(@hello()) // this also works
```
These macro calls will expand to:
```lua
print((1+2))
print(("hello"))
print(("hello"))
```