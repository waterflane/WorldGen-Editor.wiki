# ** ATTENTION!!! THIS WIKI IS UNDER DEVELOPMENT AND IS A NEW, UNRELEASED VERSION**

### What the mod is

WorldGen Editor is a JSON-driven Minecraft world generation mod for building island worlds without writing a full custom datapack by hand.

It is designed for:

- players who want custom island maps;
- modpack authors who want repeatable island layouts;
- developers who want to prototype world layouts quickly;
- server owners who want controlled archipelago-style worlds.

### Main features

- JSON-based island generation from `config/worldgen_editor/continents.json`
- datapack-style world preset: `WorldGen Editor: Islands`
- support for single islands, ocean cuts, and generated archipelagos
- soft terrain reshaping instead of flat forced terrain replacement
- climate-aware land and ocean biome selection
- per-entry biome exclusions
- reload command for future chunk generation
- support for Fabric, Forge, and NeoForge
- separate previewer for planning layouts before creating a world

### How it works

The mod does **not** hard-replace all world generation with one flat custom generator.  
Instead, it works closer to vanilla:

1. the custom world preset is selected;
2. vanilla noise generation remains the base;
3. the mod reads island entries from `continents.json`;
4. those entries are turned into an island mask;
5. the mask influences terrain shape, ocean placement, and biome routing.

That approach makes the result more stable and more compatible with normal Minecraft terrain features. vanilla generator has already been created.