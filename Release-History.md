# Release History

The remastered branch is cumulative. Each alpha jar contains the previous compatible fixes unless its release notes explicitly say otherwise. Never load multiple Wolff jars together.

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

