This page lists all operators available in Clue.

## Binary operators
### Arithmetic
- `+` Addition
- `-` Subtraction
- `*` Multiplication
- `/` Division
- `%` Modulo
- `^` Exponentiation

These operators remain unchanged from Lua.

### Comparison
- `==` Equals
- `!=` Not equals
- `<` Less than
- `>` Greater than
- `<=` Less than or equals
- `>=` Greater than or equals

Only the not equals operator changed, `!=` must be used instead of `~=`

### Bitwise
- `&` AND
- `|` OR
- `^^` XOR
- `~` NOT
- `<<` Left shift
- `>>` Right shift

When compiling Clue will assume the version of Lua you're compiling to supports bitwise operations and uses the same symbols as Clue.

If you're using LuaJIT you can use the `-jitbit` flag to make Clue load the `bit` library and use it for bitwise operations.

You can choose the name of the variable that stores the `bit` library, and you will be able to use the library yourself with the same variable.

(For example, to name the variable `bit`: `--jitbit=bit`)

