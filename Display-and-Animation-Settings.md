# Display and Animation Settings

Open an NPC's **Display** tab and select **Flan's Mod Settings**.

Available controls include Flan gun-animation behavior and **Display Hurt Effect**. Exact choices can vary by build, but gun animation modes include shooting-only and shooting-with-reload behavior.

## Transparent block line of sight

Open **Transparent Block LOS** from the Flan settings screen to configure this behavior per NPC.

- **Normal** keeps standard line-of-sight and projectile collision behavior.
- **See Through** permits target detection through eligible blocks, but the NPC still waits or moves for a clear firing line.
- **See + Fire Through** permits both detection and Flan projectile fire through eligible blocks.

The separate **Vision block limit** and **Firing block limit** fields accept values from 0 to 64. They control the maximum number of eligible blocks that a sight or firing trace may cross.

Eligible blocks include plants and bushes, leaves, webs, fences and fence gates, glass blocks, glass panes and iron bars, vines, and ladders. Other full solid blocks still block sight and fire. Projectile bypass applies only to Flan projectiles fired by CustomNPC ranged attacks; it does not change player weapons or global block collision.

Existing NPCs default to **Normal**.

## Shoot-only mode

When configured for shooting only, the NPC should not play the Flan reload animation or reload sound. Shooting and reload mode enables both.

## Armor and CustomNPC animations

Flan armor follows supported CustomNPC body and puppet animations, including combined-axis poses. The integration also applies when compatible CustomNPC animations are used by players.

## Compatibility behavior

Newer TAP builds and Flan's Mod Ultimate use different `GunAnimations` method signatures. The remastered build detects the available form at runtime. If an unknown cosmetic animation API is encountered, it disables that animation and logs the problem instead of crashing packet handling.
