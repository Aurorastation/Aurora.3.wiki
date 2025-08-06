Persistence is the term used for objects that are persistent across rounds, it's managed by the subsystem (SSpersistence).

# Adding new persistent object types

Adding objects (`/obj`) to the persistence subsystem is quite easy.  
There are four important things that you'll need to use to make an object persistent:
- `/obj/proc/persistence_get_content()`
- `/obj/proc/persistence_apply_content(content, x, y, z)`
- `SSpersistence.register_track(object, ckey)`
- `SSpersistence.deregister_track(object)`

## Object implementation

The first two procs are empty base implementations in `/obj`.  
Your object (e.g. `/obj/item/paper`) needs to override both procs and implement them.  
Here is what to do:

`persistence_get_content()` is the method that the subsystem uses to save your object at the end of the round.  
The proc needs to return an associated list of all the things you like to save about your object.  
E.g. for paper:  
```
/obj/item/paper/persistence_get_content()
	var/list/content = list() // Create an associated list
	content["title"] = name // Store value one in it
	content["text"] = info // Store value two in it
	return content // Return the result back to the subsystem that called the proc
```

`persistence_apply_content(content, x, y, z)` is the method that the subsystem uses to load your object at the start of the round.  
The proc will be feed your previously saved content and additionally x, y, z coordinates, though, those can possibly be null depending on the use case.  
E.g. for paper:  
```
/obj/item/paper/persistence_apply_content(content, x, y, z)
	set_content(content["title"], content["text"]) // Process the contents you previously saved
	src.x = x // Handle coordinates if your object is applicable
	src.y = y
	src.z = z
	for(var/obj/object in loc) // Pin to noticeboard - Additional logic that your object might like to have
		if(istype(object, /obj/structure/noticeboard))
			var/obj/structure/noticeboard/notice_board = object
			notice_board.add_papers_from_turf()
```

## Register/Deregister

After implementing the save/load logic, you also need to notify the subsystem that your object either now needs to be tracked or it no longer needs to be tracked.  
Here is what to do:

Depending on your object and use case, there needs to be a point where the object starts to get tracked.  
In the example of papers, it is the moment the paper gets added to a notice board:
```
// We're in the method that gets called when a paper is added to a notice board
SSpersistence.register_track(attacking_item, ckey(usr.key)) // attacking_item = The paper, ckey(usr.key) = The user that just added the paper to the board
```
Call the register proc on user driven events (e.g. paper added to board) - The subsystem will register all objects loaded from the database on round start. While technically not an issue, only very specific objects / use cases should accept a register during the objects init.  
Note here: The ckey is optional and can be null, which for some objects might be needed. The ckey is used for future moderation purposes and should represent the player that added user generated content - This is not always possible and will/should be considered on any moderation effort. (For example: A player might pin a random paper to a board, that doesn't necessarily makes them responsible for its contents).

Then there is the moment where your object might get removed/deleted - In that case we need to make the subsystem aware of it:
```
// We're in the method that gets called when a paper is removed from a notice board
SSpersistence.deregister_track(P) // P = paper
```

## Object expiration

Persistent data always needs an expiration date. This date is used to eventually remove stale data and the default is defined by `PERSISTENT_DEFAULT_EXPIRATION_DAYS` (in days). This value is automatically assigned to each object handled by the subsystem.

Depending on the object type / use case, you can safely override this value for your object. To do that, just assign `var/persistance_expiration_time_days` in `/obj/...your_type` a new int value. You can find the default implementation in `/obj`.

The expiration date has two effects:
- Objects that have expired will not be instantiated during the round start.
- Objects that have expired and the expiration date is older then `PERSISTENT_EXPIRATION_CLEANUP_DELAY_DAYS` will be removed from the database permanently during the subsystems init.

## Notes

- Register and deregister should not be called multiple times, while the case is handled by the subsystem, it might indicate a flaw in your objects game logic.
- When an object is hard deleted (`/obj/Destroy()`) it will also get deregistered. This is a technical fallback and should not be relied on if possible.
- Only objects on the station Z-level are considered by the subsystem. Objects that try to register themselves while they are off-ship or wandered off-ship after registering them will not be saved.
- When updating the get/apply procs contents of an existing object, you might loose content when you don't load everything provided by the subsystem that has been saved on previous code versions. A workaround is to load the current values and load what has been previously used and handle both values - When saving (get proc), provide only the new [migrated] content to "migrate" the objects previous database version to a new one with the first round after your changes. A follow-up PR should remove the old code handling the previous content version to have a clean implementation at the end.

## Summary

Override `/obj/proc/persistence_get_content()` and `/obj/proc/persistence_apply_content(content, x, y, z)` within your object. Return what you want to save, handle the loading and add your custom logic if needed.  
Call `SSpersistence.register_track(your_object, player_ckey)` when the object needs to be made persistent.  
Call `SSpersistence.deregister_track(your_object)` when it no longer needs to be persistent.

# Subsystem inner workings

The persistence subsystem is a regular subsystem that doesn't fire, it primarily only has an initialize and shutdown phase.

During the init phase the subsystem does the following:
- Clean the database of objects that have expired and passed the additional delete threshhold.
- Load all non-expired data from the database and instantiate them (create objects, apply data, register them).

During the shutdown phase the subsystem does the following:
- Save new object tracks into the database (tracks that don't have a tracking ID).
- Update existing tracks, if their contents have changed (ckey, content, x-y-z) during the round (also resets their lifespan).
- Expire tracks that no longer are registered in-game but exist in the database.

Additionally the subsystem contains helper methods for database interaction, safely getting and applying object content and the above two mentioned procs for registering and deregistering tracks.

The subsystem has its own log: `persistence.log`  
Under "MC" the subsystem shows the count of actively tracked objects during the round.  
Under "MC" > "Globals: Edit"-VV you can filter by "persistence_register" to look at the currently tracked objects and their values.