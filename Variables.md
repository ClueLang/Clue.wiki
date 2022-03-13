## Local variables
Local variables are defined in the same way as Lua:
```
local number = 1;
local string = "hello!"; //strings can also be multi-lined without using [[]]
local bool = false;
local x, y = 2.3, 5.8; //like in Lua multiple variables can be defined at once.
```

## Global variables
While globals can be defined the same way it's done in Lua, Clue adds a `global` keyword:
```
global x = 3;
```
This way it can be easier to remember which variables are globals.

If the version of Lua you're compiling to does not allow you to define globals using a metatable, the `--rawsetglobals` flag will make Clue call `rawset` when defining globals:
```lua
x = 3; --output without the flag enabled
```
```lua
rawset(_G, "x", 3); --output with the flag enabled
```

## Static variables
Static variables work similar to global variables, but they are not inserted into \_G (the global environment).

They can be useful when the Lua version you're using is slow with globals, does not allow them or you just don't want to pollute \_G.

Note that due to the way Lua handles locals at file scope (yes statics are just that) you may not be able to define more than around 200 statics.

Since statics are locals are file scope, they will act like globals _only inside Clue code_ (because every Clue file is merged into one).

To avoid issues with the scope statics must first be declared and then edited (otherwise it might use variables that don't exist at file scope and error):
```
static a, b, c; //the ; can be omitted here
a = 1;
b = a + 3;
```

## Altering variables
Altering already defined variables works the same way as Lua, but Clue adds special operators to make some common operations easier:
```
local a, b, c, d, e, f, g, h;
a = 0;
b += 1;
c -= 2;
d *= 3;
e /= 4;
f ^= 5;
g ..= "6";
h ?= 7;
```
This code would be converted to:
```lua
local a, b, c, d, e, f, g, h;
a = 0;
b = b + 1;
c = c - 2;
d = d * 3;
e = e / 4;
f = f ^ 5;
g = g .. [[6]];
h = h and 7;
```

### Pseudo variables
The `$` "variable" can only be used when altering other variables, it rappresents the variable we are currently altering:
```
local a = 3;
a += $;
print(a); //this will print 6
```
When altering more variables at once a number can be put after the `$` to rappresent which variable it's referring to:
```
local a, b = "world!", "Hello ";
a, b = $2, $1;
print(a..b) //will print "Hello world!"
```
The first variable is `$1` the second is `$2` and so on. `$0` is not valid and will cause an error.