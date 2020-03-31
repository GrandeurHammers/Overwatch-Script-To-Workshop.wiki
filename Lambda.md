# Lambda

In the workshop, colors cannot be stored. The example below allows different components of a project to store colors using the `StoreColor` [enum](Enums.md) then use `ConvertColorToRaw` to convert the `StoreColor` to the workshop constant `Color`.

```c#
rule: "Make Effect"
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    // Get a random color.
    StoreColor randomColor = <StoreColor>RandomInteger(0, 12);

    // Create the effect.
    ConvertColorToRaw(randomColor, (Color color) => {
        CreateEffect(AllPlayers(), Effect.Sphere, color, EyePosition(EventPlayer()), 1, EffectRev.VisibleTo);
    });
}

void ConvertColorToRaw(ref StoreColor color, BlockLambda<Color> make)
{
    // Convert StoreColor to the workshop constant Color.
    switch (color)
    {
        case StoreColor.Aqua:      make.Invoke(Color.Aqua); break;
        case StoreColor.Blue:      make.Invoke(Color.Blue); break;
        case StoreColor.Green:     make.Invoke(Color.Green); break;
        case StoreColor.LimeGreen: make.Invoke(Color.LimeGreen); break;
        case StoreColor.Orange:    make.Invoke(Color.Orange); break;
        case StoreColor.Purple:    make.Invoke(Color.Purple); break;
        case StoreColor.Red:       make.Invoke(Color.Red); break;
        case StoreColor.SkyBlue:   make.Invoke(Color.SkyBlue); break;
        case StoreColor.Team1:     make.Invoke(Color.Team1); break;
        case StoreColor.Team2:     make.Invoke(Color.Team2); break;
        case StoreColor.Turquoise: make.Invoke(Color.Turquoise); break;
        case StoreColor.White:     make.Invoke(Color.White); break;
        case StoreColor.Yellow:    make.Invoke(Color.Yellow); break;
    }
}

enum StoreColor
{
    Aqua, Blue, Green, LimeGreen, Orange, Purple, Red, SkyBlue, Team1, Team2, Turquoise, White, Yellow
}
```

The 3 lambda types `BlockLambda`, `ValueLambda`, and `MacroLambda` can all be executed by running the `Invoke` method. The amount of parameters `Invoke` requires depends on how many parameters the type is defined with. For the example above, `BlockLambda<Color>` takes one parameter of type `Color`. More parameter types can be added by seperating the types with commas, for example: `BlockLambda<define, Effect, Color>`.

Lambdas are constant types. This means that variables with any of the lambda types cannot be changed, similarly to workshop constants like `Color`. If this is something you need to do, consider using the [listener pattern](#alternate-listener-pattern) instead of lambdas.

---

There is no limit to the amount of parameters a lambda can have. For the examples below, only 2 are used.

### Block Lambda

A block of code that does not return a value.

```c#
() => {

}
```

```c#
// Without parameters
BlockLambda parameterLess = () => {
};
// With parameters
BlockLambda<t1, t2> withParameters = (t1 p1, t2 p2) => {
};
```

### Value Lambda

A block of code that returns a value.

```c#
() => {
    return expression;
}
```

```c#
// Without parameters
ValueLambda<returnType> parameterLess = () => {
    return expression;
};
// With parameters
ValueLambda<returnType, t1, t2> withParameters = (t1 p1, t2 p2) => {
    return p1 + p2;
};
```

### Macro Lambda

An expression that returns a value. This is useful for reevaluation.

```c#
() => expression;
```

```c#
// Without parameters
MacroLambda parameterLess = () => expression;
// With parameters
MacroLambda<returnType, t1, t2> withParameters = (t1 p1, t2 p2) => expression;
```

## Alternate listener pattern

Lambdas are constant workshop types, meaning lambda variables cannot be changed. The pattern below introduces a different strategy.

```c#
void Example()
{
    ListenerBase alternateLambda = new UpdateListener();

    // 50% chance to change the "lambda".
    if (RandomInteger(0, 1) == 0)
        alternateLambda = new AnotherUpdateListener();

    // Call the lambda.
    alternateLambda.Call();
}

class ListenerBase
{
    public virtual void Call() "Call Listener" {}
}

// Potential lambda 1
class UpdateListener : ListenerBase
{
    public override void Call()
    {
        SmallMessage(AllPlayers(), "Update called!");
    }
}

// Potential lambda 2
class AnotherUpdateListener : ListenerBase
{
    public override void Call()
    {
        SmallMessage(AllPlayers(), "Another update called!");
    }
}
```
