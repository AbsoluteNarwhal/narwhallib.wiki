## Nether Surface Structures

Narwhal Lib adds a new structure type for nether structures. It ensures structures are actually on the ground, rather than inside a wall.

Here is an example of its usage in a structure datapack:

```json
{
  "type": "narwhallib:nether_surface",
  "biomes": "#mymod:has_structure/example_structure",
  "step": "surface_structures",
  "spawn_overrides": {},
  "terrain_adaptation": "beard_thin",
  "start_pool": "mymod:example_structure",
  "size": 1,
  "check_radius": 5,
  "clearance": 6
}
```

> [!WARNING]
> The placement conditions for this structure type are quite strict, so many placement attempts fail. You may need to set the spacing and separation for your structure much lower than you would expect.
