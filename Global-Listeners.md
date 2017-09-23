Global Listeners are a simple way to maintain global lists of datums grouped by a global ID string. They replace the old Wireless system; new code should use listeners instead of wireless.


# Listening
To add a datum to a global listener ID, the target object must create a `/listener` instance. The object will remain in the list until the listener is qdeleted - delete the listener object to remove the datum from the list. All listener instances associated with an object must be deleted when that object is deleted, or else they may block it from GCing.

Basic Usage:
```dm
/obj/mything
	var/listener/listener

/obj/mything/Initialize()
	. = ..()
	listener = new(src, "mythings")

/obj/mything/Destroy()
	QDEL_NULL(listener)
	return ..()
```

# Accessing
To iterate through all objects belonging to a specific ID, use `/proc/get_listeners_by_type(id, type)`. ID must be a string, and type must be `/datum` or a datum subtype.

Iteration Example:
```dm
for (var/thing in get_listeners_by_type("mythings", /obj/mything)
	var/obj/mything/object = thing
	object.do_the_thing()
```

List Ref Example:
```dm
var/list/mythings = get_listeners_by_type("mythings", /obj/mything)
```

This list is safe to mutate or reuse elsewhere.