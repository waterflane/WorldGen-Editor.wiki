### `type: "island"`

This is the default land entry.

Use it for:

- main islands
- starting islands
- long narrow islands
- custom coastlines
- large central landmasses

Example:

```json
{
  "type": "island",
  "name": "Long Island",
  "x": 0,
  "z": 0,
  "radius": 850,
  "stretch_x": 1.6,
  "stretch_z": 0.75,
  "rotation": 20,
  "shape_power": 2.4,
  "roughness": 0.18
}
```

### `type: "ocean"`

This entry removes land from other masks and replaces it with ocean-shaped space.

Use it for:

- straits
- bays
- inner seas
- irregular coast cuts
- breaking one large island into several sections

Example:

```json
{
  "type": "ocean",
  "name": "Central Strait",
  "x": 350,
  "z": 0,
  "radius_x": 260,
  "radius_z": 1200,
  "rotation": 28,
  "shape_power": 1.35,
  "roughness": 0.2,
  "shore_width": 0.22
}
```

### `type: "archipelago"`

This entry creates many smaller islands inside one parent cluster area.

Important behavior:

- the archipelago is one logical source structure;
- it does **not** become one giant island;
- child islands are placed deterministically;
- children inherit biome exclusions and shaping rules from the parent entry.

Use it for:

- scattered island chains
- tropical island groups
- outer ring islands
- complex ocean regions with many separate land pieces

Example:

```json
{
  "type": "archipelago",
  "name": "Western Archipelago",
  "x": -1800,
  "z": 700,
  "radius": 1100,
  "count": 18,
  "min_radius": 90,
  "max_radius": 260,
  "spread": 0.9,
  "spacing": 1.2,
  "min_stretch": 0.65,
  "max_stretch": 1.6,
  "min_shape_power": 1.2,
  "max_shape_power": 3.8,
  "roughness": 0.22,
  "shore_width": 0.17,
  "noise": {
    "seed": "western_archipelago"
  }
}
```

### Archipelago-only fields

- `count`
  - Target number of child islands
- `min_radius`
  - Minimum child island size
- `max_radius`
  - Maximum child island size
- `spread`
  - How much of the cluster radius can be used
- `spacing`
  - How strongly child islands try to avoid overlapping
- `min_stretch`
  - Minimum child island stretch
- `max_stretch`
  - Maximum child island stretch
- `min_shape_power`
  - Minimum child island base shape power
- `max_shape_power`
  - Maximum child island base shape power
