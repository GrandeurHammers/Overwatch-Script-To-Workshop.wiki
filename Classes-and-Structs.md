Classes and structs can contain variables and methods. They are defined at the rule level.
```c#
class DeathZone
{
    public define Location;
    public define Radius;
}
```
To create an object from a class or struct, use the `new` keyword.
```js
DeathZone zone = new DeathZone();
zone.Location = Vector(x, y, z);
zone.Radius = 5;
```
Types can have constructors which will run when an object is created.
```c#
class DeathZone
{
    public define Location;
    public define Radius;

    public DeathZone(define location, define radius)
    {
        Location = location;
        Radius = radius;
    }
}

DeathZone zone = new DeathZone(Vector(x,y,z), 5);
```

## Type variables
Type variables are defined with the name of the type instead of the `define` keyword.
```C#
define globalvar normalVariable;
define DeathZone deathZone;

method reduceZone(DeathZone zone)
{
    zone.Radius /= 2;
}
```

`foreach`'s variable works with types.
```c#
define globalvar deathZoneArray;

...

foreach(DeathZone zone in deathZoneArray)
    zone += Vector(0, 0.5, 0);
```

## Casting
Casting variables can be done by preceeding an expression with the type name in between `<` and `>`.
```ts
<Type>expression;
```
Methods and variables can be called from a casted variable.
```c#
define globalvar deathZoneArray;

...

for (define i = 0; i < CountOf(deathZoneArray); i++)
    (<DeathZone>deathZoneArray[i]).Location += Vector(0, 0.5, 0);
```

## Classes vs Structs
Creating a class object with `new` returns a reference to the class, while creating a struct object returns the struct itself. In the example below, if `MyType` is set as a `struct` then this will print `4` then `2`. If `MyType` is set a class, it will print `4` then `4`. 
```c#
rule: "Class and Struct Test"
{
    MyType type = new MyType();
    changeValue(type);

    SmallMessage(AllPlayers(), type.valueInType);
}

method changeValue(MyType type)
{
    type.valueInType = 4;
    SmallMessage(AllPlayers(), type.valueInType);
}

struct/class MyType
{
    public define valueInType;

    public MyType()
    {
        valueInType = 2;
    }
}
```
Structs are stored like arrays in the workshop. Since the workshop method `Append To Array` flattens arrays, `Append(myArray, new Struct())` will not work as expected. For structs, instead do `myArray[CountOf(myArray)] = new Struct()`. However, since `new` for classes returns references as a number, `Append(myArray, new Class())` will work as expected.

## Class Memory Handling
A maximum of 1000 classes can be allocated at a time. 

The `delete` keyword is used to free memory when a class object is done being used. `delete` does not need to be used with structs. 
```js
delete(zone);
```

There are methods that can be used to debug class memory usage.
- `ClassMemoryRemaining()`: Gets the remaining number of classes that can be created.

- `ClassMemoryUsed()`: Gets the number of classes that were created.

- `ClassMemory()`: Gets the percentage of class memory taken.