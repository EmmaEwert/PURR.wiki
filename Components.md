Put these on a named prefab to automatically import from a `Type`d object from Tiled.

All importable components must inherit from `PURR.Component`, which provides gameobject-wide pause
functionality, and declares `OnTileImport` and `OnObjectImport` callbacks.

# PhysicsOverlapper

Supplies an `OverlapBox` method for checking collisions, with optional offset.