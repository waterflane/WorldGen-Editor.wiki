Main config file:

```text
config/worldgen_editor/continents.json
```

If the file does not exist, the mod creates a default archipelago example.

The file is read:

- once when the mod initializes, so a default file can be created early;
- again when a world/server starts, before the island mask is rebuilt for that world's seed;
- again when `/worldgen_editor reload` is used.

This means you can edit `continents.json` from the main menu and then create a new world without restarting the game.

After editing the config while a world is already running, use:

```text
/worldgen_editor reload
```