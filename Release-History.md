# Release History

The remastered branch is cumulative. Each release jar contains the previous compatible fixes unless its release notes explicitly say otherwise. Never load multiple Wolff jars together.

## Current version: 8.0.5

Version numbers use `major.minor.patch`:

- **Major** increases identify very large updates.
- **Minor** increases identify large updates.
- **Patch** increases identify small updates and fixes.

Version 8.0.5 makes the rendered hull follow the NPC's actual horizontal displacement rather than the copied Flan proxy's potentially divergent yaw. Moving vehicles face their real travel direction; stopped vehicles retain their last direction. The tracked pivot option is now a slow forward-moving **tight turn**, so it no longer rotates the model at zero speed.

Version 8.0.4 calculates Ground Driving steering and motion before Minecraft moves the NPC, eliminating the previous one-tick mismatch between displacement and displayed hull yaw. Vanilla strafe/forward input is suppressed for enabled Ground Driving NPCs, and non-pivoting vehicles clear residual turn rate when stopped. Explicit tracked pivoting remains controlled by **Allow pivot turn**.

Version 8.0.3 adds an optional per-NPC Ground Driving path preview. Red particles mark the remaining path, green particles mark the current steering/lookahead point, and flame marks the endpoint. It updates twice per second, samples long paths to at most 48 markers, and retains the existing diagnostic log under the renamed **Path debug** switch.

Version 8.0.2 keeps an enabled Ground Driving vehicle's rendered hull aligned with the controller's gradual heading. The older body helper no longer replaces that yaw with collision/path displacement, preventing cars and tanks from appearing to travel sideways. Turret/head aim, intentional reversing, legacy vehicle movement and saved settings are unchanged.

Version 8.0.1 prevents a client crash in modern TAP when an older saved gun resolves an attachment type but has no matching attachment item stack. The invalid attachment is skipped during rendering; the gun and its NBT are not modified. The optional hooks are ignored by Flan forks that do not expose the modern TAP renderer methods.

Version 8.0.0 adds an opt-in, server-authoritative Ground vehicle driving controller with forward-only wheeled motion, smoothed steering, acceleration/braking, speed-dependent turn radius, corner lookahead, reversing, tracked pivot behavior, recovery, presets and lightweight vehicle separation. Existing Ground NPCs retain their previous movement until the controller is enabled.

Version 7.1.0 adds optional per-NPC transparent-block sight and Flan projectile firing controls, with separate 0-64 block limits. Existing NPCs retain normal line-of-sight behavior unless the option is enabled.

Version 7.0.0 established this numbering scheme for the remastered CustomNPC+ 1.11.1-compatible build. It includes the cumulative compatibility, behavior, configuration, profiling and performance work listed below.

## Major remastered milestones

- **CustomNPC+ 1.11.1 compatibility:** updated direct/mixin integrations while retaining Minecraft 1.7.10 and Java 8.
- **Range support:** configurable combat, view and navigation limits up to 512, with server authority.
- **Rendering and benchmarks:** client/server measurement, safe geometry caching, wheel de-duplication, conservative group visibility and track-frame selection.
- **Path performance:** progressive target searches, path block-read caching, partial pursuit reuse and adaptive search radii.
- **Terrain mobility:** per-NPC Legacy, Ground, Watercraft and Amphibious profiles.
- **Movement facing:** vehicle bodies follow travel while independent turrets retain combat aim.
- **AA fire control:** corrected muzzle origins, Flan projectile physics and moving-target leading without aim snapping.
- **One-shot stat imports:** equipment buttons import once, after which normal NPC fields remain editable.
- **Resistance menu clarity:** readable labels and tooltips without changing saved data or calculations.
- **Flan fork compatibility:** newer TAP vector and gun-animation API adapters while retaining Ultimate/older support.

Detailed engineering notes remain in the matching source archive and branch documentation files (`ALPHA_*.md`, benchmark guides and compatibility reports).
