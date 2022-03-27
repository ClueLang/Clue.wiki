## Numbers
Numbers work the same way as they do in Lua:

```
local a = 10
local c = 15.3
local c = 30e10
local b = 0xFF
local d = 0b1011
```

Note that not all verions and modifcations Lua may support all of these ways to make numbers.

## Booleans
Booleans use different operators:
- `and` -> `&&`
- `or` -> `||`
- `not` -> `!`

```
if (condition1 && condition2) || !condition3 {
    //...
}
```

## Strings
Strings are converted to literal strings when compiling:
```
local a = "hello world"
local b = "
    text
"
```
the above is compiled to:
```
local a = [[hello world]]
local b = [[
    text
]]
```
This is temporary and will be changed.

## Tables
Tables work the same way they do in Lua, but with a few additions:

### Metatables
Metatables get a little easier to do with the new `meta` keyword:
```
local mytable = {
    x = 3,
    meta index = {b = 5}
};
```
This table would have a metatable with the `__index` metamethod that points to the table `{b = 5}`.

All metamethods names are the same as Lua's but without the `__`, except for a few operator related metamethods that can use the operator itself:
```
local othertable = {
    meta + = fn() {/* ... */}
};
```

### Conditional indexing
If you're not sure if you're indexing a table or not you can use `?.`, `?[` or `?::` to check beforehand:
```
x = a.b?.c;
y = a?.b.c;
z = a?.b?.c;
```
This code will be converted to:
```lua
x = (a.b and a.b.c);
y = (a and a.b.c);
z = (a and a.b and a.b.c);
```
Note that it only checks if the variable exists, it does not check if it's a table or something that can be indexed.

Also note that calling functions while using conditional indexing may sometimes lead the output to call the function/method more than once.