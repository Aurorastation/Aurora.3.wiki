This is currently a work in progress while the PR is being finalized

## Overview
A ghost-role needs a role definition, which defines what mob is spawned in, what equipment they have and how they look.
This is done via the `/datum/ghostspawner`.
There are subtypes for humans (which offerer additional options that are only relevant for humans) and simple mobs.

Unless `select_spawnpoint()` is specifically overwritten, the first available spawnpoint of the spawnpoint types in `var/list/spawnpoints` is selected
If you wish to overwrite `select_spawnpoint()` ensure it returns null or a turf


