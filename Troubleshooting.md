# Troubleshooting

## Added NPC buttons are missing

Symptoms include missing **Flan's Mod Settings**, **Display Hurt Effect**, or the **Melee / Ranged / Armor / Vehicle** controls.

- Remove duplicate or older Wolff jars.
- Confirm CustomNPC+ 1.11.1 and a supported Flan build loaded.
- Check `latest.log` or `fml-client-latest.log` for mixin initialization/errors.
- In a development environment, add the MixinTweaker and `wolffsmod.mixins.json` program arguments shown in [Installation](Installation).

## A vehicle or armor model turns white/translucent

Test with only one supported renderer, never OptiFine and Angelica together. Keep the safe geometry cache enabled, collect a log, identify the exact model/content pack, and compare against plain Forge. Do not assume a missing texture and a render-state leak are the same problem.

## NPCs do not fight at the configured maximum range

Confirm the server's `MaximumNPCCombatRange`, the individual NPC aggro/ranged values, entity tracking distance, loaded chunks, line of sight and target/faction settings. A client setting cannot override the server. Combat range does not guarantee navigation or load remote chunks.

## NPC runs away or tactical behavior fails at range

Check `NPCNavigationRange`, terrain reachability and tactical movement settings. Long-range pathfinding can return a useful partial route without finding the final destination. Use `/wolffserverbenchmark` to determine whether repeated path searches are expensive.

## Turret snaps, points sideways, or cannot elevate

Record the exact vehicle, target direction and ammunition. Verify content-pack yaw/pitch limits and turret rotation speeds. Gradual alignment is intentional; a sudden snap before firing is a bug. Some AA models impose their own elevation limits.

If a Ground Driving vehicle's entire hull appears sideways while it travels forward, use version 8.0.2 or newer. This is separate from a turret intentionally aiming to the side. Reversing can also intentionally move opposite the hull heading when enabled.

## Flan projectile overshoots

Cycle Vehicle **No → Yes** if ammunition changed and you want to import its current projectile speed. Confirm the NPC's editable projectile speed matches the desired weapon behavior. Unusual homing physics or incorrect muzzle points require content-specific investigation.

## An old gun crashes modern TAP while rendering an attachment

Version 8.0.1 guards modern TAP's attachment pre/post render helpers against incomplete attachment data sometimes retained by guns saved under older Flan/TAP versions. The malformed attachment is not drawn, but the base gun continues rendering and no saved NBT is rewritten. If this still crashes, include the new crash report because a different TAP render path may be involved.

## Requesting help

Include:

- the crash report and complete `latest.log`/FML log;
- exact Wolff, CustomNPC+, Forge and Flan versions;
- renderer and content-pack names;
- singleplayer or dedicated server;
- reproducible steps and the affected NPC/vehicle;
- relevant config and benchmark report, if performance-related.
