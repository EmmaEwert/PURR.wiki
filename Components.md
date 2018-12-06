Put these on a named prefab to automatically import from a `Type`d object from Tiled.

All importable components must inherit from `PURR.Component`, which provides gameobject-wide pause
functionality, and declares `OnTileImport` and `OnObjectImport` callbacks.

## DigitalMoveHandler
Runs delegates while receiving directional input.

## GridBumpee
[`GridBumpee`]: #GridBumpee
Runs delegates when bumped into.

## GridBumper
[`GridBumper`]: #GridBumper
Notifies a [`GridBumpee`] to call its delegates when bumping into its child collider.

## GridCollider
[`GridCollider`]: #GridCollider
Allows a [`GridMover`] to collide with things.

## GridMover
[`GridMover`]: #GridMover
Moves one unit length in one of the four cardinal directions.

## PhysicsOverlapper
Supplies an `OverlapBox` method for checking collisions, with optional offset.

Used by [`GridBumper`] and [`GridCollider`], among others.
```csharp
GetComponent<PhysicsOverlapper>()?
.OverlapBox<Disturber>(direction)?
.Disturb();
```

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