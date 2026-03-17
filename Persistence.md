> [!WARNING]
> The subsystem is currently undergoing major refactoring and changes.  
> This page as a result may be currently not up-to-date.  
> Ask the dev team if things don't add up.

# Overview

The Persistency Subsystem (often referred to as "persistence" or "persistency") is the framework responsible for preserving data across rounds.

With the current implementation, any /obj can be made persistent with minimal effort. Other data types may require additional changes.

## Technical Intent

**Subsystem:** `SSpersistence`

The subsystem manages all active tracks (objects and data marked for persistence) and handles their saving at round end and restoration at round start.
It relies on an SQL connection to an existing, migrated database.

### Lifecycle

- **Round Start**
  - Runs an async cleanup job, removing all tracks that have been expired for more than 30 days (`PERSISTENT_EXPIRATION_CLEANUP_DELAY_DAYS`).
  - Instantiates saved tracks, applies their content, and registers them.

- **Round End**
  - Processes all active tracks:
    - New objects → inserted into the DB.
    - Changed objects → updated in the DB.
    - Inactive objects → marked as expired.

### Logging and Runtime Information

- Dedicated log file: `persistence.log`
- In MC (Master Controller):
  - Displays the count of actively tracked objects.
- In MC > Globals: Edit (VV):
  - Filter by persistence_register to inspect currently tracked objects and their values.

## /obj

`/obj` is the base type that provides optional persistence functionality.

Key Properties (mostly internal, used by subsystem directly, not type logic)

- Whether the object is actively tracked.
- Track ID.
- Persistency author ckey.
- Default expiration time (PERSISTENT_DEFAULT_EXPIRATION_DAYS = 30).

Extension Points (Implementation for persistent types)

- Two method stubs must be overridden to implement persistence for a new type:

```dm
/obj/proc/persistence_get_content()
/obj/proc/persistence_apply_content(content, x, y, z)
```

- `persistence_get_content()`
  - Called at round end. Must return an associated list of values to save.  
  - The list itself can be empty, use case for that for example are some types of trash.

- `persistence_apply_content(content, x, y, z)`
  - Called at round start. Receives the saved list and spawn coordinates, and must apply them to the object.
  - Example that need saving depending on the game logic:
    - name
    - description
    - icon_state
    - icon path
    - sound file paths
    - And whatever makes your type special

## /obj/item – Persistent Trash

Items (`/obj/item/`) support a special variable: `persistency_considered_trash` (default: `false`)

When set to true, objects (e.g. snack wrappers) automatically become persistent if dropped outside custodial areas and maints (e.g. in hallways).

- If the trash is picked up or disposed into custodial areas (area flagged with `AREA_FLAG_PREVENT_PERSISTENT_TRASH`), it is automatically deregistered.

This makes it simple to introduce new persistent trash types without rewriting base logic.

## Adding a New Persistent Type

Content Handling

- Override `/obj/proc/persistence_get_content()`
  - Return an associated list of values to save.
- Override `/obj/proc/persistence_apply_content(content, x, y, z)`
  - Apply saved values (name, desc, sounds, icon state, etc.) and set coordinates.

Expiration

- Override `persistence_expiration_time_days` if needed.
- Use with caution—longer expiration times increase runtime object counts.
- Expired tracks are skipped at round start and later deleted during cleanup.

Registration / Deregistration

- Call `SSpersistence.register_track(object, ckey)` when your object should be tracked.
  - Example: Papers get registered when pinned to a notice board.
  - The ckey should represent the player causing the register event if applicable
    - Depending on game logic and use case, the ckey might not be viable for moderation purposes, hearts and minds.
  - Only objects on the main map level (Horizon) get tracked. Persistency is not support for away sites or shuttle away from the ship.
- Call `SSpersistence.deregister_track(object)` when tracking should stop.
  - Example: Papers get deregistered when unpinned.
  - Note: `SSpersistence.deregister_track` will be called when the object gets deleted (`/obj/Destroy()`) - Do not rely on this use case if possible, this is a technical fallback primarily.

Saved content versioning considerations

- When updating get/apply procs of existing persistent types:
  - Old content may be lost if not handled in apply/get.
  - Recommended approach:
    - Load both old and new formats (contents of the list).
    - On save, only persist the new format (migrates data forward).
    - In a follow-up PR, remove old format handling.

## Summary

To add persistence to a new object type:

- Override:
  - `/obj/proc/persistence_get_content()` → return saved data.
  - `/obj/proc/persistence_apply_content(content, x, y, z)` → apply saved data.
- Add registration/deregistration logic.
- Adjust expiration time only if necessary.
- Be mindful of migration when updating existing persistent types.
- *A good example to look into would be the "papers on notice boards" implementation.*
