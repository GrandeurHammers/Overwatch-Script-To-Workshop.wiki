Methods and macros can be defined at the rule level or inside classes and structs.

Both methods and macros can take parameters and return a value. Methods can have a block, macros cannot. Macros do not generate any workshop actions, so unlike methods they can be used in conditions.

### Method syntax
```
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
### Macro syntax
```
macro name(): expr;

// With parameters
macro name(define param, TypeName typeParam): expr;
```
### Example

```
rule: "Check If AI"
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
	// Iterate through all players to check if they are an AI.
	foreach (define player in AllPlayers())
	{
		define isAI = IsAI(player);
		
		// Send the message.
		SmallMessage(EventPlayer(), <"Is <0> an AI: <1>", player, isAI>);
		
		Wait(2);
	}
}

method IsAI(define player)
{
	define currentHero = HeroOf(player);
	define heroSwap = Hero.Ana;
	/*
	Swap a player to Ana (Bastion if they are Ana), check if they are the new hero, then swap them back.
	*/
	
	if (currentHero == Hero.Ana)
	{
		heroSwap = Hero.Bastion;
	}

	ForcePlayerHero(player, heroSwap);

	define isAI = HeroOf(player) == currentHero;

	ForcePlayerHero(player, currentHero);
	StopForcingHero(player);
	
	return isAI;
}
```
```
macro Normal(define start, define end): RayCastHitNormal(start, end, null, null, true);
```

## Recursion

Methods with the `recursive` attribute can be called more than once in a stack.

### Example
```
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