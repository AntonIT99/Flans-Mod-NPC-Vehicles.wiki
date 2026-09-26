# Creating an NPC Vehicle

1. Create or edit a CustomNPC with the NPC Wand.
2. Open the **Inventory** tab.
3. Put the desired Flan vehicle, plane or AA-gun item in the NPC's main weapon slot.
4. Switch **Vehicle** from **No** to **Yes**. This imports compatible equipment statistics once.
5. Configure faction, targeting, tactical behavior and movement through the normal CustomNPC menus.
6. Save the NPC and test it in a safe area.

The vehicle control also enables the non-stat integration needed for the vehicle model, sounds and animations. Do not switch it off merely to edit a statistic; imported values are editable after the one-time import.

## Recommended checks

- Confirm the model and texture match the item/content pack.
- Confirm the vehicle faces its direction of travel.
- Give ranged vehicles compatible ammunition and verify they acquire a target.
- Watch the turret rotate gradually, wait for alignment and fire without snapping.
- Test death, vehicle destruction, chunk unload/reload and world reload.
- For ships or amphibious designs, configure [Terrain Mobility](Terrain-Mobility).

Large vehicles may extend far outside their entity hitbox. The remastered renderer uses conservative visibility handling so ships and high-FOV views are not culled solely because their center is off-screen.

