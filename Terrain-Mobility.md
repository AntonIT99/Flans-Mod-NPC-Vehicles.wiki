# Terrain Mobility

Terrain mobility applies to every CustomNPC, not only vehicle NPCs. Open **AI → Movement → Terrain...**.

## Profiles

- **Legacy / Disabled:** original behavior; default for old and new NPCs.
- **Ground:** configurable land speed and maximum water depth. Depth `0` keeps the NPC out of water; `1` permits one-block shallows.
- **Watercraft:** requires continuous water under the NPC footprint, rejects land path nodes, and provides minimum water depth and water speed.
- **Amphibious:** permits land and water routing with independent speeds.

This supports ships, sharks, amphibious vehicles, ordinary humans that avoid water, and water-adapted humanoids.

Settings are stored in the NPC's existing AI NBT, so they survive world saving, cloning and normal editor synchronization. Missing settings load as Legacy for saved-world compatibility.

Watercraft validation covers the NPC pathfinding footprint rather than checking only one center block. Very large hitboxes, narrow channels, shore steps and modded liquids still require in-game testing.

