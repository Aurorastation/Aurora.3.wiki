# Persistence

Table of contents

- Overview
- For contributors:
  - What can be made persistent
  - Guide on persistent objects
  - Guide on persistent type defines (persistent generics and history / character history)
- For maintainers:
  - Subsystem lifecycle
  - Persistent type defines (Generics and History)

## Overview

The persistence subsystem / persistence framework is responsible for managing, creating and in the end saving any form of persistent content. It's the primary way of making any content persistent from round to round.

It is heavily tied into the game's database and features different ways to make different things persistent across rounds, namely: Objects, generics and history.

- Persistent objects are objects deriving from `/obj/`, primarily `/obj/item/`. This form of persistence is the only form that actually creates new objects by default when a new round starts. The objects existence is enough to be a valid form and can freely expanded by additional information on the object.
- Persistent generics are information that don't belong into the mere existence of an object like persistent objects but don't have uniform data like history records. Nearly everything could be put into generics (there comes its name from). This type of persistence can be used for anything that doesn't require instantiation (objects) or features a record style format (history).
- Persistent history is the second form of non-object persistence and a more structured format compared to generics. Any type of information that is either reoccuring, dependant on previous information or generally in a record form belongs into this category. The amount of data that can be saved is rather limited but provides more strongly defined structure.

## Persistent mechanics

In depth explanations and how to use each form of persistence.

### Objects

`/obj` is the base type that provides optional persistence functionality.

Key Properties (mostly internal, used by subsystem directly, not type logic)

- Whether the object is actively tracked.
- Track ID.
- Persistency author ckey.
- Default expiration time (`PERSISTENT_DEFAULT_EXPIRATION_DAYS = 30`).

Extension points (Implementation for persistent types)

- Two method stubs must be overridden to implement persistence for a new type:

```dm
/obj/proc/persistent_objects_get_content()
/obj/proc/persistent_objects_apply_content(content, x, y, z)
```

- `persistent_objects_get_content()`
  - Called at round end by the subsystem for the object. Must return an associated list of values to save.  
  - The list itself can be empty, if the objects existence is already enough and doesn't require more information.

- `persistent_objects_apply_content(content, x, y, z)`
  - Called at round start  by the subsystem for the object. Receives the saved list and spawn coordinates, and must apply them to the object.
  - In here the object can handle additional logic after getting spawned. The coordinates must be set yourself and the content list processed depending on whatever has been saved in `persistent_objects_get_content()`.
  - Note that the object instantiated by the subsystem at round start is instantiated without init args. Objects that depend init args should fall back to ? INITALIZE_HINT_LATELOAD` during Init, as this will give the subsystem the chance to apply the content and the object to continue with init logic after the subsystem is done in LateInitialize.

- `get_persistence_hint()`
  - Persistent objects should provide a mechanics hint explaining what persists, how persistence is enabled or cancelled, and any relevant exclusions. Override /obj/proc/get_persistence_hint() and return persistence_hint("Description") to display the shared calendar marker and expiration tooltip. The duration defaults to persistent_objects_expiration_time_days; pass an explicit duration when describing another saved resource, and refreshes_each_round   = TRUE for stock whose expiration resets on each round-end save. These arguments only control the displayed information and must match the actual saving behavior. Actively tracked objects without an override receive a generic marker automatically.

#### /obj/item – Persistent Trash

Items (`/obj/item/`) support a special variable: `persistency_considered_trash` (default: `false`)

When set to true, objects (e.g. snack wrappers) automatically become persistent if dropped outside custodial areas and maints (e.g. in hallways).

- If the trash is picked up or disposed into custodial areas (area flagged with `AREA_FLAG_PREVENT_PERSISTENT_TRASH`), it is automatically deregistered.

This makes it simple to introduce new persistent trash types without rewriting base logic.

#### Adding a new persistent object

Content Handling

- Override `/obj/proc/persistent_objects_get_content()`
  - Return an associated list of values to save.
- Override `/obj/proc/persistent_objects_apply_content(content, x, y, z)`
  - Apply saved values (name, desc, sounds, icon state, etc.) and set coordinates.

Expiration

- Override the variable `persistent_objects_expiration_time_days` if needed, provide a number (in days).
- Use with caution—longer expiration times increase runtime object counts.
- Expired tracks are skipped at round start and later deleted during cleanup.

Registration / Deregistration

- Call `SSpersistence.objectsRegisterTrack(object, ckey)` when your object should be tracked.
  - Example: Papers get registered when pinned to a notice board.
  - The ckey should represent the player causing the register event if applicable.
    - Depending on game logic and use case, the ckey might not be viable for moderation purposes, hearts and minds.
  - Only objects on the main map level (Horizon) get tracked. Persistency is not support for away sites or shuttle away from the ship.
- Call `SSpersistence.objectsDeregisterTrack(object)` when tracking should stop.
  - Example: Papers get deregistered when unpinned.
  - Note: `SSpersistence.objectsDeregisterTrack` will be called when the object gets deleted (`/obj/Destroy()`) - Do not rely on this use case if possible, this is a technical fallback primarily. Register and deregistering should be covered manually - Missing events for these use cases likely will result in sudden appreance of objects that should've been no longer be persistent in the first place.

Saved content versioning considerations

- When updating get/apply procs of existing persistent types:
  - Old content may be lost if not handled in apply/get.
  - Recommended approach:
    - Load both old and new formats (contents of the list).
    - On save, only persist the new format (migrates data forward).
    - In a follow-up PR, remove old format handling.

#### Summary on objects

To add persistence to a new object type:

- Override:
  - `/obj/proc/persistent_objects_get_content()` → return saved data.
  - `/obj/proc/persistent_objects_apply_content(content, x, y, z)` → apply saved data.
- Add registration/deregistration logic.
- Adjust expiration time only if necessary.
- Be mindful of migration when updating existing persistent types.
- *A good example to look into would be the "papers on notice boards" implementation.*

### Strong typed defines

Persistent generics and history depend on strongly-typed defines.  
These defines allow for a more rigid use of different persistent mechanics, allow stronger validation of content and make it easier to use.

Generally, a type define can or should have an attribute:  
When a type has no attribute only one of this type can be saved, if the type features an attribute, a type can be made persistent for each attribute.

E.g.:

- The Horizon position is universal, there are no variations of it, it's a persistent type without attribute and only one exists.
- Mining point records depend on an individual crew member, the type needs an attribute to be indentifiable - The attribute here is the character ID.

The macros needed to create the type defines can be found in:  
`code\__DEFINES\persistence\type_defines.dm`

The type definition themselves go into:  
`code\__DEFINES\persistence\types.dm`

Generics, history and character types feature different procs to be saved and retrieved.  
Each proc is documented in the subsystem.

Generics mainly have:

- `genericSave`
- `genericLoad`

History (and the extended version characters) have a couple more:

- `historyAddRecord`
- `historyAddCharacterRecord`
- `historyGetLastRecord`
- `historyGetLastRecords`
- `historyGetAllRecords`
- `historyGetLastRecordForAllAttributes`
- `historyGetLastRecordsForAllAttributes`
- `historyGetAllRecordsForAllAttributes`
- `historyGetCharnameByID`

In addition, each type define can have an override for `/singleton/persistent_type/proc/initialization_hook()` and `/singleton/persistent_type/proc/finalization_hook()`.  
This handy for types that require a central init call because multiple types depend on it or that don't have a single final event to save or when multiple times saving is too costly.

#### Macros usage and differences

##### Generic

`CREATE_PERSISTENT_TYPE_GENERIC(TYPE_NAME, TITLE, DESCRIPTION, REQUIRES_ATTRIBUTE)`

##### History

`CREATE_PERSISTENT_TYPE_HISTORY(TYPE_NAME, TITLE, DESCRIPTION, REQUIRES_ATTRIBUTE, EXPIRATION_RULE)`

##### Character

`CREATE_PERSISTENT_TYPE_HISTORY_CHARACTER(TYPE_NAME, TITLE, DESCRIPTION, EXPIRATION_RULE)`

#### Summary on generics and history

Define a new persistent type using one of the macros above.  
The data is quite arbitrary and not anything historic formatted? - Use a generic.  
The to-be-made persistent data has a record-like form? - Use history.  
The data is related to characters? - Use history+character.

The macro requires a name, e.g. `my_custom_type`, a title and description (these need `" "`) for display purposes. If you are using generics or history, define if the type requires an attribute, if you are using character, the attribute is already required.

If you are using history or character, you need to provide a cleanup rule. Pick one from `code\__DEFINES\persistence\cleanup.dm`.

Call `SSpersistence.<proc>` (see above) to load and save content.

Taking a look at existing types and searching for their type name in code to find how they call the subsystem and when is an easy way to understand how these types should be used. Inline documentation is also quite extensive.

## Subsystem

### Lifecycle

(Open in new tab for full resolution. The diagram is encoded with the source code, made using DrawIO.)

<img width="100" height="100" alt="Persistence-subsystem-flowchart drawio" src="https://github.com/user-attachments/assets/a5332804-8d5b-474e-b141-4c2ee5873c5e" />

### Type defines

- Types when upserted are only able to update title and description. Changes to the type name will result in a *new* type being upserted. Unused type defines do not get deleted, they can be re-used when the name is the same.

### Logging and Runtime Information

- Dedicated log file: `persistence.log`
- In MC (Master Controller):
  - Displays the state of object, generics and history caches, displays if the subsystem has been set to not save or if in panic mode (failed init).
- When using VV on the subsystem `object_track_register`, `history_cache` and `generic_cache` can be used to inspect the current holdings of the subsystem.
