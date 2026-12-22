## Custom Explorer Maps

Narwhal Lib provides a way for datapacks to create explorer maps for any structure. This even works across dimensions, vanilla or modded.

Below is an example of a loot table entry of a custom explorer map, which uses the custom loot function `narwhallib:exploration_map`:

```json
"entries": [
  {
    "type": "minecraft:item",
    "name": "minecraft:map",
    "functions": [
      {
        "function": "narwhallib:exploration_map",
        "destination": "mymod:on_end_explorer_map",
        "dimension": "minecraft:the_end",
        "decoration": "minecraft:red_x",
        "zoom": 2,
        "search_radius": 30
      },
      {
        "function": "minecraft:set_name",
        "name": { "translate": "filled_map.mymod.end_explorer_map" }
      }
    ]
  }
]
```

- `destination`: must be a structure tag containing the structure(s) the map should point to. In this example, `mymod:on_end_explorer_map` just contains end cities.
- `dimension` (optional): the dimension to search for the structure in. If left blank, it defaults to the dimension the player is currently in when they receive the map.
- `decoration`: the icon to draw at the structure's position on the map. `minecraft:red_x` corresponds to the icon used in buried treasure maps.
- `zoom`: the zoom of the map.
- `search_radius`: the maximum search radius in grid cells when locating the structure. If the structure is not found within the radius, the loot entry silently fails and no map is given to the player. Setting this value too high can cause noticeable lag when opening a chest. I recommend installing the [Structure Essentials](https://www.curseforge.com/minecraft/mc-mods/structure-essentials-forge-fabric) mod which reduces these lag spikes considerably.