Enums are a way to create custom value types for variables or can be used to create constants:
```
local car = {};
local enum {
    RED,
    GREEN,
    BLUE
}
car.color = RED;
```

## Values of an enum's values
Each enum's value has a numerical value assigned to it (the first one in the list has 1, the second 2 and so on), each one by default has a different one to allow things like comparions:
```
local enum {
    RED, //0
    GREEN, //1
    BLUE //2
}
local car1, car2, car3 = RED, RED, BLUE;
print(car1 == car2); //true
print(car2 == car3); //false
```

If for any reason you _have_ to give the enum' values a specific value, you can do that:
```
local enum {
    RED = 6, //6
    GREEN, //7
    BLUE = 20 //20
}
```
(currently this way you can only set it to a number between -32768 and 32767 and it cannot use hexadecimal numbers or floats, this is temporary and **will** be changed)

## Local, global and static enums
Enums can be either local, global or static, following the same rules that local/global/static variables have.

If the enum is static each value of the enum will use a "slot" in the local scope.