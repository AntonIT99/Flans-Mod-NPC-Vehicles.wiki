# Inventory Stat Imports

The **Melee**, **Ranged**, **Armor** and **Vehicle** buttons are one-shot import controls.

## Rule

- Switching a button from **No** to **Yes** imports that equipment category's values once.
- Leaving it at **Yes** does not continuously overwrite the NPC's statistics.
- You may edit the imported values normally in the CustomNPC Stats menus.
- Equipment changes, spawning, saving and reloading do not silently re-import values.
- To import fresh defaults, switch the category to **No**, then back to **Yes**.

Existing NPCs whose button is already **Yes** will not re-import until deliberately cycled.

## Categories

- **Melee:** imports suitable melee damage, fire aspect and attack timing from equipped weapons.
- **Ranged:** imports compatible weapon and ammunition values such as damage, speed, accuracy/spread, firing cadence and sounds.
- **Armor:** imports protection and relevant armor properties. Movement modifiers and supported special protections still apply.
- **Vehicle:** imports compatible vehicle/plane/AA statistics and enables the runtime vehicle representation, sounds and animations.

The NPC's editable projectile values are authoritative after an import. This also keeps the projectile launch and ballistic aiming calculations in agreement.

