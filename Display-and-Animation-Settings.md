# Display and Animation Settings

Open an NPC's **Display** tab and select **Flan's Mod Settings**.

Available controls include Flan gun-animation behavior and **Display Hurt Effect**. Exact choices can vary by build, but gun animation modes include shooting-only and shooting-with-reload behavior.

## Shoot-only mode

When configured for shooting only, the NPC should not play the Flan reload animation or reload sound. Shooting and reload mode enables both.

## Armor and CustomNPC animations

Flan armor follows supported CustomNPC body and puppet animations, including combined-axis poses. The integration also applies when compatible CustomNPC animations are used by players.

## Compatibility behavior

Newer TAP builds and Flan's Mod Ultimate use different `GunAnimations` method signatures. The remastered build detects the available form at runtime. If an unknown cosmetic animation API is encountered, it disables that animation and logs the problem instead of crashing packet handling.

