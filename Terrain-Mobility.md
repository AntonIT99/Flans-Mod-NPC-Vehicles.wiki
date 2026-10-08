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

## Ground vehicle driving (8.0.0)

Ground-profile NPCs can optionally use a dedicated vehicle-driving controller. Open:

**AI → Movement → Terrain... → Ground Driving...**

Set **Driving Controller** to **Yes**, or select a preset. Existing Ground NPCs keep their previous movement because the controller is disabled unless explicitly enabled.

The controller makes the hull follow its forward direction, with acceleration, braking, coasting, gradual steering, a configurable turn radius, speed-dependent wider turns, path lookahead and slowdown before corners. Wheeled vehicles cannot pivot like normal mobs. Tracked types may perform a very slow forward-moving tight turn when **Allow Tight Turn** is enabled.

Available presets are Car, Truck, Bus, Light Tank, Heavy Tank and APC. A preset only fills the settings; every value remains editable afterward.

The submenu has four pages:

- **General:** controller, preset, Wheeled/Tracked type, pivoting, reversing and path debug.
- **Speed:** forward/reverse speed, acceleration, braking and coast deceleration.
- **Steering:** steering response, steering angle, turn radius, turn rate, lookahead and corner slowdown.
- **Pathing:** stop distance, reverse threshold/distance, following distance and minimum separation.

Movement remains server-authoritative. CustomNPC continues to create and update the path; the Wolff controller converts that path into forward/reverse vehicle motion. No additional network packets are required.

As of 8.0.4, the controller calculates hull yaw and horizontal motion before Minecraft applies displacement in the same tick. Enabled Ground Driving NPCs receive no ordinary NPC strafe/forward acceleration, preventing an added diagonal component.

As of 8.0.5, the rendered hull follows actual horizontal displacement and holds its last direction while stopped. **Allow Tight Turn** uses a slow forward crawl instead of stationary rotation, so Ground Driving vehicles do not turn at zero speed.

The initial release also includes short reverse recovery, path recalculation after prolonged obstruction, and staggered local checks that prevent enabled Ground vehicles from overlapping. Individual wheel animation and route-history convoys are not part of 8.0.0.

## Path debug (8.0.3)

Set **General → Path debug** to **Yes** on the NPC being inspected. Red dust marks its remaining navigation nodes, green particles mark the controller's current steering/lookahead point, and flame marks the path endpoint. The preview updates twice per second and samples long paths to a maximum of 48 node markers per update. The same switch retains the existing once-per-second Ground Driving diagnostic log. Leave it disabled during normal play.
