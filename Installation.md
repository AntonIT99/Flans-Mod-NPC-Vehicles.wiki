# Installation

## Requirements

- Minecraft 1.7.10 and a compatible Forge 1.7.10 installation
- Java 8
- CustomNPC+ 1.11.1
- one supported Flan's Mod implementation
- matching Flan content packs for the weapons and vehicles you intend to use

## Steps

1. Back up the world and the entire instance.
2. Remove older Wolff/Flan NPC Vehicles jars. Never load two versions together.
3. Put the remastered Wolff jar, CustomNPC+ 1.11.1 and your chosen Flan jar in `.minecraft/mods/`.
4. Install the required Flan content packs in the location expected by that Flan fork.
5. Start the game once so the Wolff configuration file is generated.
6. Confirm the main menu or Forge mod list shows all three mods.

For multiplayer, the Wolff jar, CustomNPC+ and the compatible Flan build/content must be installed on the server and participating clients. Client-only renderers such as OptiFine or Angelica remain client choices.

## Mixins

The distributed mod jar contains and launches its own mixin configuration. Players should not need to install a separate mixin mod just to make the added CustomNPC buttons appear.

For a development run configuration, add this program argument:

```text
--tweakClass org.spongepowered.asm.launch.MixinTweaker --mixin wolffsmod.mixins.json
```

Optional mixin export diagnostics use this VM argument:

```text
-Dmixin.debug.export=true
```

If the four Inventory buttons or **Flan's Mod Settings** are missing, see [Troubleshooting](Troubleshooting).

