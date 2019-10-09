## Defining variables
### Outside of rules
```
define globalvar bossPlayer = null;
define playervar trapLocation = Vector(0, 0, 0);
```
#### Setting player variables
```
target = RandomValueInArray(AllPlayers());
target.trapLocation = Vector(0, 0, 0);
```
Arrays of players work too. The following will set every player's `myPlayerVariable` to 4.
```
AllPlayers().myPlayerVariable = 4;
```
### Inside rules and methods
```
define myVar = 0;
```

### Inside structs and classes
Variables defined in classes or structs can have an accessor.
```js
define classVar = 0; // Private by default
public define anotherClassVar = 0;
```

## Type variables
Replace `define` with the name of your class or struct.
```
myClass globalvar classVar = null;

rule: "Setup"
{
    classVar = new myClass();
}
```

## Overriding workshop variables
```
define globalvar bossPlayer P = null; // This will use the global variable P in the workshop.
define globalvar skillType S[0] = -1; // This will use the global variable S at index 0 in the workshop.
```
By default, all variables defined are stored in the global and player variable A.

Add this at the top of your file above the imports to override the variables that are used internally. Make sure `globalvar`, `buildervar`, and `class` are all different.
```
usevar globalvar A; // Variable to store global variables.
usevar playervar A; // Variable to store player variables.
usevar buildervar B; // Global, used for constructing multidimensional arrays.
usevar class C; // Global, stores classes.
```