`type: "island"`

This is the normal land-producing entry. Old entries without `type` still use this behavior.

### `type: "ocean"`

Ocean entries carve water out of land entries. They are useful for straits, bays, inner seas, and unusual coast cuts. Order does not matter: ocean masks are applied after all land masks.

### `type: "archipelago"`

Archipelago entries do not create one giant island. Instead, they deterministically place many smaller child islands inside the configured cluster radius.