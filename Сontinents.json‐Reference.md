### File location

```text
config/worldgen_editor/continents.json
```

### Top-level structure

```json
{
  "enabled": true,
  "entries": []
}
```

### Top-level fields

- `enabled`
  - Global on/off switch for island generation.
  - If `false`, the preset stays effectively vanilla.
- `entries`
  - List of island-generation entries.

### Per-world state

Each world also stores:

```text
<world>/worldgen_editor/worldgen_editor.json
```

Example:

```json
{
  "enabled": true
}
```

Final logic:

```text
generation enabled = continents.json enabled && worldgen_editor.json enabled
```

### Common entry fields

These fields are shared by most entry types:

- `type`
  - Optional.
  - Supported values: `island`, `ocean`, `archipelago`
  - Default: `island`
- `name`
  - Optional display name
- `x`
  - Center X coordinate
- `z`
  - Center Z coordinate
- `radius`
  - Base radius
- `radius_x`
  - Explicit horizontal radius on X
- `radius_z`
  - Explicit horizontal radius on Z
- `stretch_x`
  - Multiplies the base radius on X
- `stretch_z`
  - Multiplies the base radius on Z
- `rotation`
  - Rotation in degrees
- `shape_power`
  - Controls the base shape before noise is applied
- `roughness`
  - Controls coastline irregularity
- `shore_width`
  - Controls soft shoreline blending
- `overlap`
  - Controls whether this entry can add on top of other land masks
- `exclude_biomes`
  - Prevents selected biomes from being used on that island or structure

### Example config

```json
{
  "enabled": true,
  "entries": [
    {
      "type": "island",
      "name": "Spawn Island",
      "x": 0,
      "z": 0,
      "radius": 950,
      "shape_power": 2.2,
      "roughness": 0.16,
      "shore_width": 0.18,
      "noise": {
        "seed": "spawn"
      }
    },
    {
      "type": "ocean",
      "name": "Central Strait",
      "x": 360,
      "z": 80,
      "radius_x": 230,
      "radius_z": 980,
      "rotation": 24,
      "shape_power": 1.35,
      "roughness": 0.18,
      "shore_width": 0.22,
      "noise": {
        "seed": "central_strait"
      }
    },
    {
      "type": "archipelago",
      "name": "Western Archipelago",
      "x": -1700,
      "z": 720,
      "radius": 1100,
      "count": 16,
      "min_radius": 90,
      "max_radius": 250,
      "spread": 0.88,
      "spacing": 1.15,
      "min_stretch": 0.7,
      "max_stretch": 1.65,
      "min_shape_power": 1.2,
      "max_shape_power": 3.7,
      "roughness": 0.22,
      "shore_width": 0.17,
      "noise": {
        "seed": "western_archipelago"
      }
    }
  ]
}
```
<img width="1051" height="780" alt="изображение" src="https://github.com/user-attachments/assets/40a40737-7bf8-476a-b81a-4ea304068bfb" />
