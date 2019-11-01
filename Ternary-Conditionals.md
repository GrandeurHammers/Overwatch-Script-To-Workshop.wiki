Ternary conditionals are defined with a condition, a consequent, and an alternative. If the condition evaluated to true, the consequent will be chosen. Otherwise, the alternative is chosen.
```
condition ? consequent : alternative
```
In the example below, `numberOfBosses` will equal 1 if there are less than 5 players, otherwise it will equal 2.
```js
define numberOfBosses = NumberOfPlayers() < 5 ? 1 : 2;
```
Ternary conditionals do not create any actions, so they can be used in conditions.