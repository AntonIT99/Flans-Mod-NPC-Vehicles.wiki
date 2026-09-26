# Combat, Aiming and Range

## Gradual aiming

Vehicle bodies and turrets rotate gradually. The NPC waits until its weapon is sufficiently aligned before firing. Target acquisition, target switching and the final firing check must not cause an instant pre-fire snap.

Vehicle movement facing is separate from turret aim: a vehicle can keep its body facing the travel direction while a turret aims elsewhere.

## Flan AA ammunition

For compatible Flan bullets, the fire-control system uses the actual muzzle/barrel origin, launch speed, ammunition speed multiplier, gravity and air drag. It predicts moving targets with smoothed velocity, conservative acceleration and iterative flight-time estimates.

The solver refreshes expensive ballistic work on a limited cadence. Existing CustomNPC accuracy/spread still supplies shot randomness. Unusual homing ammunition or content packs with incorrect barrel coordinates may need individual testing.

## Range settings

The allowed configuration range is 16–512 blocks. Default values are:

```ini
MaximumNPCCombatRange=128
NPCViewDistance=256
NPCNavigationRange=128
```

These settings are independent:

- **MaximumNPCCombatRange** allows NPC aggro/ranged settings up to that value.
- **NPCViewDistance** controls server entity tracking distance for CustomNPC entities.
- **NPCNavigationRange** controls how far path searches may operate.

Combat range does not load chunks and does not guarantee a complete route. Navigation does not always need to equal combat range: a stationary long-range weapon may fight farther than it can path, while a pursuing NPC needs enough navigation range for its intended routes.

Values above 256 are experimental and can be expensive, especially for pathfinding. Server values override a connecting client's local range values.

Progressive target searches check nearby distance bands more frequently and distant bands less often. Tactical variants use the extended range logic, but should still be tested at the exact distances and terrain used by a server.

