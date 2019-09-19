## Creating the model

<img src="https://i.imgur.com/eXiz5r9.png"/>
<img src="https://i.imgur.com/jhT2cyw.png"/>
<img src="https://i.imgur.com/cxa4gPD.jpg"/>
<details><summary>OSTW Code</summary>

```
import "C:\Users\HDdel\Desktop\Blender OSTW\cube.obj" as cube;

define playervar location;
define playervar cubeEffects = null;

rule: "Create Cube"
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Interact))
{
    location = PositionOf();

    if (cubeEffects == null)
    {
        // Create the effect
        cubeEffects = ShowWireframe(cube, AllPlayers(), location, Vector(0, 0, 0), 1, EffectRev.VisibleToPositionAndRadius, true);
    }
}

rule: "Destroy Cube"
Event.OngoingPlayer
if (IsButtonHeld(EventPlayer(), Button.Ultimate))
{
    DestroyEffectArray(cubeEffects, 6);
    cubeEffects = null;
}
```
</details>
<details><summary>Workshop Code: Try it out! Copy into Overwatch.</summary>

```
// --- Variable Guide ---
// global A[0] INTERNAL : Multidimensional Array Builder
// player A[0] location
// player A[1] cubeEffects
// player A[2] INTERNAL : Model Effects
// player A[3] INTERNAL : DestroyEffectArray index
// player A[4] INTERNAL : ContinueSkip
// player A[5] INTERNAL : ContinueSkip temp holder

rule("INTERNAL : Initial Player Values")
{

	event
	{
		Ongoing - Each Player;
		All;
		All;
	}
	
	// Action count: 1
	actions
	{
		Set Player Variable At Index(Event Player, A, 1, Null);
	}
}


rule("Create Cube")
{

	event
	{
		Ongoing - Each Player;
		All;
		All;
	}
	
	conditions
	{
		Is Button Held(Event Player, Interact) == True;
	}
	
	// Action count: 28
	actions
	{
		Set Player Variable At Index(Event Player, A, 0, Position of(Event Player));
		Skip If(Not(Compare(Value In Array(Player Variable(Event Player, A), 1), ==, Null)), 26);
		Set Player Variable At Index(Event Player, A, 2, Empty Array);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1.0001, 1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-1, 1, -1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-1, 1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-1, 1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-1, 1, 1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1.0001, 1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1.0001, 1, 1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1.0001, 1, -1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1, -1, 1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1.0001, 1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-1, 1, 1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-0.9999, -1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-0.9999, -1, 1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1, -1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-1, 1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-0.9999, -1, -1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-0.9999, -1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-0.9999, -1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(-0.9999, -1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1, -1, -1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1, -1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1, -1, 1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1, -1, -1), 1)), Add(Value In Array(Player Variable(Event Player, A), 0), Multiply(Vector(1.0001, 1, -1), 1)), Red, Visible To Position And Radius);
		Set Player Variable At Index(Event Player, A, 2, Append To Array(Value In Array(Player Variable(Event Player, A), 2), Last Created Entity));
		Set Player Variable At Index(Event Player, A, 1, Value In Array(Player Variable(Event Player, A), 2));
	}
}


rule("Destroy Cube")
{

	event
	{
		Ongoing - Each Player;
		All;
		All;
	}
	
	conditions
	{
		Is Button Held(Event Player, Ultimate) == True;
	}
	
	// Action count: 18
	actions
	{
		Wait(0.016, Ignore Condition); // ContinueSkip Wait
		Skip If(Compare(Value In Array(Player Variable(Event Player, A), 4), ==, 0), 3); // ContinueSkip Skipper
		Set Player Variable At Index(Event Player, A, 5, Value In Array(Player Variable(Event Player, A), 4));
		Set Player Variable At Index(Event Player, A, 4, 0);
		Skip(Value In Array(Player Variable(Event Player, A), 5));
		Set Player Variable At Index(Event Player, A, 3, 0);
		Skip If(Not(Compare(Value In Array(Player Variable(Event Player, A), 3), <, Count Of(Value In Array(Player Variable(Event Player, A), 1)))), 9);
		Destroy Effect(Value In Array(Value In Array(Player Variable(Event Player, A), 1), Value In Array(Player Variable(Event Player, A), 3)));
		Destroy Effect(Value In Array(Value In Array(Player Variable(Event Player, A), 1), Add(Value In Array(Player Variable(Event Player, A), 3), 1)));
		Destroy Effect(Value In Array(Value In Array(Player Variable(Event Player, A), 1), Add(Value In Array(Player Variable(Event Player, A), 3), 2)));
		Destroy Effect(Value In Array(Value In Array(Player Variable(Event Player, A), 1), Add(Value In Array(Player Variable(Event Player, A), 3), 3)));
		Destroy Effect(Value In Array(Value In Array(Player Variable(Event Player, A), 1), Add(Value In Array(Player Variable(Event Player, A), 3), 4)));
		Destroy Effect(Value In Array(Value In Array(Player Variable(Event Player, A), 1), Add(Value In Array(Player Variable(Event Player, A), 3), 5)));
		Set Player Variable At Index(Event Player, A, 3, Add(Value In Array(Player Variable(Event Player, A), 3), 6));
		Set Player Variable At Index(Event Player, A, 4, 1);
		Loop;
		Set Player Variable At Index(Event Player, A, 4, 0);
		Set Player Variable At Index(Event Player, A, 1, Null);
	}
}
```
</details>

Models can be imported into Overwatch using the `ShowWireframe` method.

ShowWireframe(**Model** Model, **Player** Visible To, **Vector** Location, **Vector** Rotation, **Number** Scale, **EffectRev** Reevaluation **const bool** Get Effect IDs)
- *Model*: The variable containing the model constant.
- *Visible To*: The players the model is visible to.
- *Location*: The location the model will be displayed.
- *Rotation*: The rotation of the model as a directional vector. If it is a vector constant, the rotation will be pre-calulated and will consume less server load (much less).
- *Scale*: The scale of the model.
- *Reevaluation*: Specifies which of this methods inputs will be continuously reevaluated, the model will keep asking for and using new values from reevaluated inputs.
- *Get Effect IDs*: If true, the method will return the effect IDs used to create the model. Use DestroyEffectArray() to destroy the effect. This is a boolean constant.

Overwatch has a maximum of 128 effects. Each line in the model requires 1 effect. Be aware of how many lines your model has.

<img src="https://i.imgur.com/JyC4rJB.png/">

## Collision, physics and interacting with the model
Using dummy bots, you can make the model have collision.
<img src="https://i.imgur.com/8CPRsS7.png"/>
<img src="https://i.imgur.com/tvJuyTv.jpg"/>
<details><summary>OSTW Code</summary>

```
import "C:\Users\HDdel\Desktop\Blender OSTW\ico_sphere.obj" as ballModel;

define globalvar ballLocation = Vector(121.99, 11.50, -227.77);
define globalvar dummy;

rule: "Create Ball"
{
    // Create the dummy bot and store it into a variable.
    CreateDummyBot(Hero.Torbjorn, Team.All, 1, ballLocation);
    dummy = PlayersInSlot(1, Team.All);

    // Make the dummy invisible
    SetInvisible(dummy, InvisibleTo.All);

    // Make the dummy immortal
    SetStatus(dummy, null, Status.Invincible, 9999);

    // Create the effect
    ShowWireframe(ballModel, AllPlayers(), PositionOf(dummy) + Vector(0, 0.75, 0), Vector(0, 0, 0), 1, EffectRev.VisibleToPositionAndRadius, false);
}

rule: "TP to arena"
Event.OngoingPlayer
if (IsAlive() & HasSpawned() & EventPlayer() != dummy)
{
    Teleport(EventPlayer(), Vector(111.422, 12.673, -217.379));
}
```
</details>
<details><summary>Workshop Code: Try it out! Copy into Overwatch.</summary>

```
// --- Variable Guide ---
// global A[0] INTERNAL : Multidimensional Array Builder
// global A[1] ballLocation
// global A[2] dummy

rule("INTERNAL : Initial Global Values")
{

	event
	{
		Ongoing - Global;
	}
	
	// Action count: 1
	actions
	{
		Set Global Variable At Index(A, 1, Vector(121.99, 11.5, -227.77));
	}
}


rule("Create Ball")
{

	event
	{
		Ongoing - Global;
	}
	
	// Action count: 35
	actions
	{
		Create Dummy Bot(Hero(Torbjörn), Team(All), 1, Value In Array(Global Variable(A), 1), Vector(0, 0, 0));
		Set Global Variable At Index(A, 2, Players In Slot(1, Team(All)));
		Set Invisible(Value In Array(Global Variable(A), 2), All);
		Set Status(Value In Array(Global Variable(A), 2), Null, Invincible, 9999);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, -1, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, 0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, 0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, 0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, 0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, -1, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, -1, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, -0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, -0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, 0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, 0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.894425, -0.447215, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.894425, -0.447215, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, -1, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.894425, -0.447215, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, -0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, -0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, -1, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, -0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, -0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, -0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.894425, 0.447215, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.894425, 0.447215, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, 0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, 0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, 0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, 0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, 0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, 0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, 0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, 0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.894425, -0.447215, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.894425, -0.447215, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, -0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, -0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, -0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.276385, -0.447215, -0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, -0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, -0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.7236, -0.447215, -0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.894425, 0.447215, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, 0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, 0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, 0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, 0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, -0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, -0.52572), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, -0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, -0.85064), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.894425, 0.447215, 0), 1)), Red, Visible To Position And Radius);
		Wait(0.016, Ignore Condition);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.894425, 0.447215, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, 1, 0), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, 1, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, 0.85064), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, 1, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, 0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, 1, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(-0.7236, 0.447215, -0.52572), 1)), Red, Visible To Position And Radius);
		Create Beam Effect(All Players(Team(All)), Grapple Beam, Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0, 1, 0), 1)), Add(Add(Position of(Value In Array(Global Variable(A), 2)), Vector(0, 0.75, 0)), Multiply(Vector(0.276385, 0.447215, -0.85064), 1)), Red, Visible To Position And Radius);
	}
}


rule("TP to arena")
{

	event
	{
		Ongoing - Each Player;
		All;
		All;
	}
	
	conditions
	{
		And(And(Is Alive(Event Player), Has Spawned(Event Player)), Compare(Event Player, !=, Value In Array(Global Variable(A), 2))) == True;
	}
	
	// Action count: 1
	actions
	{
		Teleport(Event Player, Vector(111.422, 12.673, -217.379));
	}
}
```
</details>

Import code: **N6DEH**

The dummy bot must be on the opposite team in order for it to have collision. Since the model is linked to the dummy's location, it can be affected by knockback abilities. To make it immovable, have the model set to a constant location and a rule that teleports the dummy bot back to the right position if it is moved.

![Ball](https://media.giphy.com/media/mAPTyYbx23VH69kwiF/giphy.gif)