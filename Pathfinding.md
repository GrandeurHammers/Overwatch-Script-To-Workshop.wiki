# Pathfinding
#### Horizon Demo
https://www.youtube.com/watch?v=MXabjsMDmEs
<details>
<summary>Full OSTW code</summary>

```js
import "!Horizon.pathmap" as map;

rule: "Pathfind to cursor."
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    PlayEffect(AllPlayers(), PlayEffect.BadExplosion, Color.Green, LookingAtSpot(), 0.25);
    PathfindAll(dummies, map, LookingAtSpot());
}

define playervar dummyIndex = 0;
define playervar lastDummy;
define playervar addToTeam = Team.Team1;
define playervar dummies = EmptyArray();

rule: "Create dummy"
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.SecondaryFire))
{
    CreateDummyBot(Hero.Soldier76, addToTeam, dummyIndex, PositionOf(), FacingDirectionOf());
    dummyIndex++;
    lastDummy = LastCreatedEntity();
    dummies = Append(dummies, lastDummy);

    if (dummyIndex == 6)
    {
        dummyIndex = 0;
        addToTeam = Team.Team2;
    }
}
macro LookingAtSpot(): RayCastHitPosition(EyePosition(), Destination(EyePosition(), FacingDirectionOf(), 100), null, null, false);

rule: "TP to dummy"
Event.OngoingPlayer
if (IsCommunicating(EventPlayer(), Communication.VoiceLineRight))
{
    Teleport(EventPlayer(), lastDummy);
}

rule: "Fix"
Event.OngoingPlayer
if (IsPathfindStuck(EventPlayer(), 1))
{
    SmallMessage(AllPlayers(), "stunned");
    FixPathfind(EventPlayer());
}
```
</details>

Workshop import code: **PPN5C**

---

To pathfind a player, import a `.pathmap` file with the path map data of the map you want to pathfind in. If the map you want to pathfind in is not in [modules](https://github.com/ItsDeltin/Overwatch-Script-To-Workshop/tree/master/Deltinteger/Deltinteger/Modules), see the **Creating Pathmaps** section.

```js
import "!Horizon.pathmap" as horizonMap;

rule: "Pathfind to cursor."
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    PlayEffect(AllPlayers(), PlayEffect.BadExplosion, Color.Green, LookingAtSpot(), 0.25);

    // Pathfinds a single player to the spot the player is looking at.
    Pathfind(lastDummy, horizonMap, LookingAtSpot());

    // Pathfinds an array of players to the spot the player is looking at.
    // Faster than using Pathfind on individual players.
    PathfindAll(dummies, horizonMap, LookingAtSpot());
}
macro LookingAtSpot(): RayCastHitPosition(EyePosition(), Destination(EyePosition(), FacingDirectionOf(), 100), null, null, false);

```
Because of how large pathmap data can get, I recommend using seperate workshop codes for each map.

Methods:
<details>
<summary>Pathfind</summary>

Moves a player to the specified position by pathfinding.

Parameters:
- *Player*: The player to move.
- *PathMap*: The path to use during pathfinding.
- *Destination*: The destination to move the player to.
</details>
<details>
<summary>PathfindAll</summary>

Moves an array of players to the specified position by pathfinding.

Parameters:
- *Players*: The array of players to move.
- *PathMap*: The path to use during pathfinding.
- *Destination*: The destination to move the players to.
</details>
<details>
<summary>StopPathfinding</summary>

Stops pathfinding for the specified players.

Parameters:
- *Players*: The players that will stop pathfinding.
</details>
<details>
<summary>IsPathfinding</summary>

Checks if the target player is currently pathfinding.

Parameters:
- *Players*: The player to check.
</details>
<details>
<summary>IsPathfindStuck</summary>

Returns true if the specified player takes longer than expected to reach the next pathfind node.

Parameters:
- *Players*: The player to check.
- *Speed Scalar*: The speed scalar of the player.
</details>
<details>
<summary>FixPathfind</summary>

Fixes pathfinding for a player by teleporting them to the next node. Use in conjunction with IsPathfindStuck().

Parameters:
- *Players*: The player to fix pathfinding for.
</details>

# Creating Pathmaps

Pathmaps can be created to customize pathfinding.

To start, import the workshop code `PJY86` and enable the map you want to create a pathmap for.

## Controls

| Key                             | Action                                        |
|---------------------------------|-----------------------------------------------|
| `Ultimate`                      | Create node                                   |
| `Crouch + Ultimate`             | Delete closest node                           |
| `Interact (f)`                  | Select/deselect closest node                  |
| `Crouch + Interact (f)`         | Deselect all nodes                            |
| `Secondary Fire (m2)`           | Create segments between all selected nodes.   |
| `Crouch + Secondary Fire (m2)`  | Delete segments between all selected nodes.   |
| `Ability 1 (Shift)`             | Change next segment's attribute.              |
| `Voice Line Right`              | Connect selected segments as path.            |
| `Voice Line Left`               | Only connects all segments to first selected. |
| `Voice Line Up`                 | Compile Pathmap.                              |
| `Hello`                         | Update shown nodes.                           |

## Creating the path
Pathfinding will move between the nodes. If 2 nodes are connected by a segment, pathfinding will move between them. Press `Ultimate` to create some nodes.
<img src="https://i.imgur.com/On9ehtH.jpg"/>
To connect the segments so pathfinding will move between them, select both of them with `interact` then press `Secondary Fire (m2)`. Selecting a node will change its color to green.
<img src="https://i.imgur.com/poxQpPe.jpg"/>
If multiple nodes are selected, segments will be created between all of them. 
<img src="https://i.imgur.com/yTUvsLB.jpg"/>

### Attributes

Press `Ability 1 (Shift)` to toggle the next segment's attribute. The "Attribute" text at the top of the screen will display the current attribute.

| Attribute | Description                                                              | ID |
|-----------|--------------------------------------------------------------------------|----|
| Normal    | Pathfinds between nodes.                                                 | 0  |
| One-way   | Pathfinds only from the first selected node to the second selected node. | 1  |

<img src="https://i.imgur.com/WrzBF6o.png"/>

One-way nodes will have a purple marker indicating the direction it is going.

<img src="https://i.imgur.com/JIPBald.png">

---
Because of the limited amount of effects that can be shown, only some nodes are shown at a time. Press `Hello` to update the nodes shown around you.

## Compiling
After completing your path map, press `Voice Line Up` to compile. This will display 2 messages: `Compiling...` followed by `Compile Finished!`. Open the inspector and click `copy current CSV values` on the `GLOBAL` variable target. Due to a workshop bug, sometimes CSV values won't update unless you scroll the current action number slider.
<img src="https://i.imgur.com/AkarTpD.png"/>

Save the copied data into a new file with the `.csv` extension. Drag and drop the `.csv` file into `Deltinteger.exe`. This will create the `.pathmap` file on the same directory as the `.csv` file. The resulting file should look something like this:
```xml
<?xml version="1.0" encoding="utf-16"?>
<PathMap>
  <Nodes>
    <Vertex X="-4.07" Y="2.18" Z="5.83" />
    <Vertex X="-3.72" Y="5.18" Z="14.24" />
    <Vertex X="0.97" Y="2.17" Z="1.07" />
    <Vertex X="-4.24" Y="2.18" Z="-4.2" />
    <Vertex X="-8.6" Y="2.18" Z="0.27" />
    <Vertex X="10.3" Y="0.18" Z="1" />
    <Vertex X="8.93" Y="0.18" Z="-8.11" />
    <Vertex X="21.6" Y="1.17" Z="-6.56" />
    <Vertex X="28.89" Y="1.43" Z="-2.87" />
  </Nodes>
  <Segments>
    <Segment Node1="1" Node2="0" />
    <Segment Node1="0" Node2="4" />
    <Segment Node1="4" Node2="3" />
    <Segment Node1="3" Node2="2" />
    <Segment Node1="2" Node2="0" />
    <Segment Node1="5" Node2="2" />
    <Segment Node1="5" Node2="8" />
    <Segment Node1="5" Node2="7" />
    <Segment Node1="5" Node2="6" />
    <Segment Node1="8" Node2="7" />
    <Segment Node1="8" Node2="6" />
    <Segment Node1="7" Node2="6" />
  </Segments>
</PathMap>
```
Import the `.pathmap` file in your script to use.
```C++
import "C:/Users/HDdel/Desktop/csv.pathmap" as map;

rule: "Pathfind to cursor."
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    PlayEffect(AllPlayers(), PlayEffect.BadExplosion, Color.Green, LookingAtSpot(), 0.25);
    Pathfind(dummy, map, LookingAtSpot());
}

define playervar dummy;

rule: "Create dummy"
Event.OngoingPlayer
if (IsCommunicating(EventPlayer(), Communication.Acknowledge))
{
    CreateDummyBot(Hero.Soldier76, Team.Team1, 1, PositionOf(), FacingDirectionOf());
    dummy = LastCreatedEntity();
}

macro LookingAtSpot(): RayCastHitPosition(EyePosition(), Destination(EyePosition(), FacingDirectionOf(), 100), null, null, false);
```

## Editing .pathmap files

To edit `.pathmap` files, drop the file into `Deltinteger.exe` which will generate workshop code that can be used to edit the file. Follow the compiling steps again to save.