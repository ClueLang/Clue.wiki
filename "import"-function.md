The `import` function loads the functions inside the `_modules` table, it works very similarly to Lua's `require` function so if you know how to use `require` you also know how to use `import`.

Just like `require`, `import` will cache the return value of the imported file and importing it twice will make it directly return the cached value without recalling the file.

## Differences between `import` and `require`
There are only 2 differences `import` and `require`, there are:
* `.` must be used for directories instead of `\` or `/` (in Lua using the slashes was not intended anyway)
* If an imported file returns `nil`/nothing Clue will also return `nil` (Lua's `require` instead returns `true`, for some reason)

## Loading Lua files in Clue code
Loading a Lua file in Clue is actually very simple, the `require` function has not been altered so using it will work just fine.
```
local x = require("myLuaFile");
local y = import("myClueFile");
```
