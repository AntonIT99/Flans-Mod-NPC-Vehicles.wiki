# Configuration Reference

The configuration is generated in the instance's `config` directory after the mod starts. Back it up before major changes and restart after changing options marked by their comments as restart-required.

## NPC Range Settings

| Option | Default | Limits | Purpose |
|---|---:|---:|---|
| `MaximumNPCCombatRange` | 128 | 16–512 | Maximum editable NPC aggro/ranged range |
| `NPCViewDistance` | 256 | 16–512 | Server tracking distance; restart required |
| `NPCNavigationRange` | 128 | 16–512 | NPC path-search range; restart required |

On multiplayer, the server's range settings are authoritative and are synchronized to clients.

## NPC Path Performance

| Option | Default | Purpose |
|---|---:|---|
| `Reuse expensive partial pursuit paths` | true | Briefly reuses useful partial ground-pursuit paths |
| `Use adaptive NPC path search radius` | true | Sizes each ground search to its destination plus detour room |
| `Minimum NPC path search radius` | 32 | Minimum adaptive search sphere; range 8–256 |
| `NPC path search detour margin` | 24 | Extra detour room; range 4–256 |
| `Cache NPC path block reads` | true | Reuses block reads only within one synchronous path search |

These optimizations do not reduce configured combat or navigation distance. Disable an individual option to compare with legacy behavior.

## CustomNPC Target Search Optimization

`EnableProgressiveTargetSearch=true` staggers searches by distance. Defaults in ticks are: Near 5, Close 10, Medium 20, Long 40, Distant 80 and Maximum 160. `DebugTargetSearchProfiling=false` should remain off during normal play.

## Client Side Settings

Important defaults include:

- `Cull verified offscreen vehicle groups=true`
- `Select vehicle track animation frames=true`
- `Ignore frustum check for NPC vehicles=true`
- `Ignore frustum check for large entities=true`
- `Large NPC entity size=5`
- `Enable safe vehicle geometry cache=true`
- `Avoid duplicate vehicle wheel rendering=true`

Visibility culling uses conservative model bounds and camera matrices. Unknown or dynamic groups remain visible. Track frame selection renders one verified alternative frame based on wheel motion; disable it for a nonstandard model that displays incorrectly.

`Enable static vehicle render group batching` is retained as a legacy setting, but command batching is bypassed to preserve textures and transparency under OptiFine and Angelica.

## General Settings

- `Entity update range=512`: range in blocks for vehicle updates.
- `Shooting particles=true`: enables supported vehicle firing particles.

## Content Packs

The **Content Packs** category enables model registration for the listed official, Manus, TAP, Wolff and other supported packs. Disable packs you do not install when appropriate, and restart after changing model registration.

