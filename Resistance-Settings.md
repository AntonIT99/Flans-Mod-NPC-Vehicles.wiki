# Resistance Settings

Open **Stats → Resistance**.

- **Disable All Damage:** Yes makes the NPC immune to all damage.
- **Minimum Hit Damage:** separate thresholds for Arrow, Melee and Explosion damage.
- **Required (0 = Off):** hits below the entered value are ignored; a hit equal to or above it is accepted. Zero disables that threshold.

Example: a value of `10` ignores a damage value of `9`, while `10` or more can damage the NPC. This can simulate armor that small-caliber weapons cannot penetrate.

The clearer menu labels only describe existing behavior. Resistance calculation and saved NBT values remain compatible with older worlds.

