## for
The `for`'s block or statement will execute while the expression evaluates to true. After every loop, the iterator will update.
```
for (define i = 0; i < CountOf(AllPlayers()); i++)
{
    define teamID = RandomInteger(0, 4);

    SmallMessage(AllPlayers()[i], <"team: <0>", teamID + 1>);

    AllPlayers()[i].team = teamID;
}
```

## foreach
`foreach` will iterate through each value in an array.
```
define radius = 8;

define locations = [Vector(56.64, 21.00, -67.14), Vector(50.46, 9.15, -92.95), Vector(30.00, 14.00, -77.91), Vector(82.59, 12.68, -88.21)];

for (define loc in locations)
{
    CreateEffect(AllPlayers(), Effect.Sphere, Color.Red, loc, radius, EffectRev.VisibleTo);
}
```

`foreach` takes an optional repeater parameter. It makes the `foreach` faster, but uses more actions. For example:
```
rule: "Repeater test."
Event.OngoingPlayer 
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    define start = TotalTimeElapsed();    
    foreach 5 (define player in AllPlayers()) // 5 is the repeater count
    {
        SmallMessage(player, "hello!");
    }
    define finished = TotalTimeElapsed();
    SmallMessage(EventPlayer(), <"time finished: <0>", finished - start>);
}
```

| Repeater count  | Time to Complete | Actions |
| --------------- | ---------------- | ------- |
| 1               | 19 ms            | 12      |
| 2               | 10 ms            | 14      |
| 3               | 6 ms             | 16      |
| 4               | 5 ms             | 18      |
| 5               | 3 ms             | 20      |

The number of actions scale with the number of statements in the `foreach`.

## while
The `while`'s block or statement will execute while the expression evaluates to true.
```
while (scanning)
{
    if (AngleOfVectors(cameraPos, cameraLookingAt, targetPlayer) < 45)
    {
        scanning = false;
        SmallMessage(targetPlayer, "Warning: Detected by camera!");
    }
}
```