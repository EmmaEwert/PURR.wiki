# Core

Components with general uses.

## ControllerInputModule
Standard input module with mouse events disabled.

## EventListener
Runs delegates when a specific event is invoked.

## Logger
Provides delegatable methods for logging to Unity's console.

## PlayerEventSystem
Standard EventSystem which automatically assigns a `GameObject` tagged "Player" on as the first selected object.

## PURR.Component
Base class which PURR-based importable components must inherit from.

# PURR

Components with specific uses.

Put these on a named prefab to automatically import from a `Type`d object from Tiled.

All custom importable components must inherit from `PURR.Component`, which provides gameobject-wide pause
functionality, and declares virtual `OnTileImport` and `OnObjectImport` callbacks.

## DigitalMoveHandler
Runs delegates while receiving directional input.

## Disturbee
[`Disturbee`]: #Disturbee
Runs delegates when disturbed by a [`Disturber`].

## Disturber
[`Disturber`]: #Disturber
Notifies a [`Disturbee`] to call its delegates when disturbing its child collider.

## FreeMover
[`FreeMover`]: #FreeMover
Moves in the direction given by an input vector.

## GridBumpee
[`GridBumpee`]: #GridBumpee
Runs delegates when bumped into by a [`GridBumper`].

## GridBumper
[`GridBumper`]: #GridBumper
Notifies a [`GridBumpee`] to call its delegates when bumping into its child collider.

## GridCollider
[`GridCollider`]: #GridCollider
Allows a [`GridMover`] to collide with things.

## GridMover
[`GridMover`]: #GridMover
Moves one unit length in one of the four cardinal directions.

## Importee
Runs delegates when importing.

## PhysicsJumper
Moves by adding impulse to an attached rigidbody.

## PhysicsMover
Moves by adding force to an attached rigidbody.

## PhysicsOverlapper
Supplies an `OverlapBox` method for checking collisions, with optional offset.

Used by [`GridBumper`] and [`GridCollider`], among others.
```csharp
GetComponent<PhysicsOverlapper>()?
.OverlapBox<Disturber>(direction)?
.Disturb();
```

## Presettable
[`Presettable`]: #Presettable
Loads preset properties from a `Preset` asset identified by property name.

## Selectee
Sets this `GameObject` as the first selected in the EventSystem, if any.

## Spriter
Assigns sprite on import.

## SubmitHandler
Runs delegates when submit is pressed.

## TileCollider
Flags a tile type as a grid collider.

## TileObject
Flags a tile type as an object to be instantiated.