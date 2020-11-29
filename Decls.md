Decls, full type being `/datum/decl`, are a class of lazy-initialized global singletons for holding shared information and state. They are
unique by type.

Let's unpack a little:
* **Lazy-initialized**: a decl of a given type does not exist until it has first been queried. After that, it will remain alive in the game world.
* **Global singleton**: a **single** instance of every decl subtype should exist at any one time. This instance is shared between all users.
* **Unique by type**: the "name" of a decl is its full type. As mentioned before, no more than one instance of any decl type should exist.

## Basic Usage

Behind the scenes, decls are simple datums with a special interaction via the `decl_repository`. So you can simply create them as you would
create a unique datum class:

```dm
/decl/my_singleton
	var/a = 4
```

As said, this class gets created once we first query for it. To do so, we simply use the `/repository/decls/proc/get_decl(var/decl_type)`
proc:

```dm
/proc/main()
	var/decl/my_singleton/s = decls_repository.get_decl(/decl/my_singleton)
	world << s.a // will print "4"
```

## Variations

The `decls_repository` contains functions to get multiple decls, or all types of a specific decl, or all subtypes. See the following procs:
* `/repository/decls/proc/get_decls(var/list/decl_types)`
* `/repository/decls/proc/get_decls_unassociated(var/list/decl_types)`
* `/repository/decls/proc/get_decls_of_type(var/decl_prototype)`
* `/repository/decls/proc/get_decls_of_subtype(var/decl_prototype)`