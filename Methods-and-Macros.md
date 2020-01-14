Methods and macros can be defined at the rule level or inside classes and structs.

Both methods and macros can take parameters and return a value. Methods can have a block, macros cannot. Macros do not generate any workshop actions, so unlike methods they can be used in conditions.

See [defining parameters](https://github.com/ItsDeltin/Overwatch-Script-To-Workshop/wiki/Variables#parameters) for more information about defining parameters.

## Methods

```C#
method name()
{
    return expr;
}

// With parameters
method name(define param, TypeName typeParam)
{
    return expr;
}

// With return type
TypeName name()
{
    return expr;
}

// With accessor (class/struct only)
public method name()
{
    return expr;
}

// Recursive
public recursive method name()
{
    return expr;
}
```

If there are multiple return statements in a method, the return result will internally be stored as a variable.

If there is just one return statements in a method, the method will directly return the expression. If the returned expression has potentially high server load usage, depending on how the method is used it may be a good idea to store the expression in a variable before returning.

```C#
define returnedValue = // ...high server-load expression
return definedValue;
```

## Macros

```C#
macro name(): expr;

// With parameters
macro name(define param, TypeName typeParam): expr;

macro Normal(define start, define end): RayCastHitNormal(start, end, null, null, true);
```

## Recursion

Methods with the `recursive` attribute can be called more than once in a stack.

### Recursion Example

```C#
// This will output the following when a player presses interact:
// forward 0
// forward 1
// forward 2
// forward 3
// forward 4
// forward 5
// forward 6
// forward 7
// forward 8
// forward 9
// forward 10
// back 10
// back 9
// back 8
// back 7
// back 6
// back 5
// back 4
// back 3
// back 2
// back 1
// back 0

rule: "Recursion!"
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    CountUpThenDown(0);
}

recursive method CountUpThenDown(define num)
{
    SmallMessage(AllPlayers(), <"forward <0>", num>);
    MinWait();

    if (num < 10)
    {
        CountUpThenDown(num + 1);
    }

    SmallMessage(AllPlayers(), <"back <0>", num>);
    MinWait();
}
```
