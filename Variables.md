# Variables

## Defining variables

### Rule Level

```C#
globalvar define bossPlayer = null;
playervar define trapLocation = Vector(0, 0, 0);

globalvar MyClass varWithType = new MyClass();
```

Variables defined on the rule-level can be accessed with the root keyword. For example, `root.bossPlayer`.

#### Setting player variables

```C#
target = RandomValueInArray(AllPlayers());
target.trapLocation = Vector(0, 0, 0);
```

Arrays of players work too. The following will set every player's `myPlayerVariable` to 4.

```C#
AllPlayers().myPlayerVariable = 4;
```

If no player value is provided, Event Player is used by default. `myPlayerVariable = 4` is equivalent to `EventPlayer().myPlayerVariable = 4`.

### Inside blocks

```C#
define myVar = 0;

MyClass varWithType = new MyClass();
```

Variables defined inside blocks cannot be used before the position they were defined at.

### Inside structs and classes

```C#
define classVar = 0;
public define anotherClassVar = 0;

public MyClass varWithType = new MyClass();
```

Variables defined in classes or structs can have an accessor. If no accessor is provided, the variable will be private by default.

### Parameters

```C#
method myMethod(define parameter, MyClass typeParameter)
```

Parameters can additionally have workshop enum types (`Color`, `Effect`, etc.). Parameters with these types cannot be set to, but they can be used in method, macros, or constructors that use them.

```C#
method CreateMarker(define position, Color color)
{
    CreateEffect(AllPlayers, Effect.Sphere, color, position, 5, EffectRev.VisibleTo);
}
```

## Variables with types

Replace `define` with the name of your class or struct.

```C#
globalvar MyClass classVar = new MyClass();

rule: "DoThing"
{
    classVar.objectMethod();
}
```

## Overriding Workshop ID

Variables defined at the [rule level](#rule-level) and [inside blocks](#inside-blocks) can have an ID that will switch their order in the workshop. The following example will give the variable `myVar` the id `5`.

```C#
define myVar 5 = EventPlayer();
```

Variables cannot have an ID and be in the [extended collection](#extended-collection).

## Extended Collection

The extended collection extends the number of variables that can be used in the Overwatch Workshop by 1000, 128 to 1128. Variables defined at the [rule level](#rule-level), [inside blocks](#inside-blocks), and [parameters](#parameter) can be put in the extended collection. To add a variable to the extended collection, add the `!` symbol after defining the variable.

```C#
define myVar ! = EventPlayer();
```
