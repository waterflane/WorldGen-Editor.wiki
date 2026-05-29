### First launch

1. Install the correct jar for your loader.
2. Start Minecraft once.
3. The mod creates:

```text
config/worldgen_editor/continents.json
```

4. Edit the file.
5. Create a new world.
6. Select the world preset:

```text
WorldGen Editor: Islands
```

### Important rule

Editing the config does **not** rebuild old chunks.

If you change `continents.json` while a world is running, use:

```text
/worldgen_editor reload
```

That affects only **newly generated chunks**.

### Minimal example

```json
{
  "enabled": true,
  "entries": [
    {
      "x": 0,
      "z": 0,
      "radius": 100
    }
  ]
}
```

This creates one simple island near `0, 0`.
<img width="278" height="284" alt="изображение" src="https://github.com/user-attachments/assets/863225b2-3fec-48ba-9e76-bfea5dabb34e" />
