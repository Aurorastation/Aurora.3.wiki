A new garbage collector has been introduced with SMC, this comes with new features for Destroy() as well as an enforced requirement to return parent in Destroy().

# Basic Usage #
The basic purpose of `Destroy()` is to clean up all references to the source object and to then return a garbage collection hint (generally done by returning the parent). Most of the time this should be done by putting `return ..()` at the end of your `Destroy()` proc, though it generally does not matter. If you do not return parent, you must still call it & you must return a hint. If applicable, `Destroy()` should also queue the deletion of child objects that are attached to the main object. `Destroy()` should never transform an object or create more objects (like mechs do).

This is how most Destroy() procs should generally be structured:
```dm
/obj/mything/Destroy()
	some_global_list_of_mythings -= src
	return ..()
```

# Advanced Usage #
The garbage collector also understands deletion hints. Most of the time you should not need these, but they can be used when objects require special deletion behavior, such as hard-deletion or deletion immortality. These are the hints that are understood:

* `QDEL_HINT_QUEUE` -> Handle deletion normally. This is the default, you generally shouldn't need to manually specify this.
* `QDEL_HINT_LETMELIVE` -> Do not delete on *non-forced* qdel. If you use this hint, you **must** respect force deletions. The GC will ignore this hint and complain if it is returned on force-delete.
* `QDEL_HINT_IWILLGC` -> This object will handle GC itself and the GC should leave it alone. Functionally the same as LETMELIVE. Returning this hint will cause the GC to not check up on it to see if it deleted, and as such it will not be queued & use GC resources. Objects that use this hint *do not* need to obey force, but **this hint should not be used to make objects that are immortal to force-delete.**
* `QDEL_HINT_HARDDEL` -> Hard-delete this object instead of attempting to GC it. Garbage will wait until the next tick where it has free processing time to delete. Can be expensive, avoid usage if possible.
* `QDEL_HINT_HARDDEL_NOW` -> Hard-deletes this object *ASAP* (within the same stack as qdel). Works even if the garbage collector is not running or is non-responsive. Can be expensive, avoid usage if possible.
* `QDEL_HINT_FINDREFERENCE` -> Functionally identical to `QDEL_HINT_QUEUE`, except the GC will run find-references on del if `TESTING` is defined. In a non-testing compile environment, has no special behavior.

To use a hint, return it instead of returning parent. You must still call parent. If you're using `QDEL_HINT_LETMELIVE`, you *must* respect the force parameter. If you do not respect the force parameter, the GC will delete you anyways on force delete and make noise in server logs. Admin-delete uses force-delete.

Example of a Destroy() with a hint:
```dm
/obj/mything/myotherthing/Destroy()
	some_global_list_of_myotherthings -= src
	..()
	return QDEL_HINT_HARDDEL
```

Example of a Destroy() with a force-respecting hint:
```dm
/obj/mything/myotherotherthing/Destroy(force = FALSE)
	if (!force)
		world << "Something tried to delete [src]!"
		return QDEL_HINT_LETMELIVE

	// force-deletion
	world << "[src] force-deleted."
	return ..()
```

# Force Deletion #
`qdel()` has a new optional parameter that follows the thing-to-be-deleted: `force`. If force is `TRUE`, the object is force-deleted. Force delete behavior is dependent on the object being deleted, but it generally will delete objects that return immortality hints such as `LETMELIVE` and sometimes (implementation dependent) cause `IWILLGC` objects to instead return `QUEUE` so that their deletion is confirmed.

# GC Timeout #
Objects that return a `QUEUE` hint are added to SSgarbage's queue. SSgarbage will give BYOND 5 minutes (by default) to GC the object before it intervenes. If an object has not been GC'd by the timeout period, SSgarbage will assume the object is not going to GC and will hard-delete it when it has spare CPU time. SSgarbage can only run one hard-delete per garbage tick, and hard-deletions may postpone further garbage ticks depending on how expensive the hard-delete was.