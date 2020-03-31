# Enums

Enums are a set of constants. Calling an enum outputs as a number. In the below, `PowerupType.Wall` will output as 0, `PowerupType.DamageBoost` outputs as 3.

```C#
enum PowerupType
{
    Wall,
    JumpBoost,
    SpeedBoost,
    DamageBoost
}
```

You can get a random enum value by casting.

```c#
PowerupType powerup = <PowerupType>RandomInteger(0, 3)
```
