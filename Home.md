Welcome to the WorldGen-Editor wiki!
The mod now works through a datapack-style world preset. For a new world, choose this world type:

```text
WorldGen Editor: Islands
```

Inside this preset, Minecraft still uses the normal `minecraft:noise` generator, but with two modded worldgen resources:

- `worldgen_editor:island_biome_source` selects ocean and land biomes before chunk generation.
- `worldgen_editor:island_final_density` softly reshapes vanilla density so oceans form around configured islands.

This is much more stable than replacing generator internals after the vanilla generator has already been created.