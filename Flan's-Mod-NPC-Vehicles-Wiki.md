## New Features in 3.0:

### General:
* NPC can shoot Flan's bullets and grenades when shootable item in ranged slot in NPC's inventory
* When an NPC holds 2 Flan's guns, it will shoot for each burst the number of bullets of the first gun + the number of bullets of the second gun
* NPC can shoot potions, xp bottles, eggs and fireworks

### Stats:

1. _**Damage**_ from Flan's bullets and grenades is always taken into account
<br>

2. RangedStats Button in NPC inventory:
<br>
<ins>When button set to "Yes", guns and ammo values will be automatically input in NPC's stats tab. However stats values will not be read from the NPC's 
</br>
GUI but directly from Flan's Mod instead:</ins>
- _**Damage**_ from Flan's held gun and its attachments is taken into account when shooting
- _**BulletSpeed**_ from Flan's held gun nd its attachments is taken into account when shooting
- _**Spread**_ from Flan's held gun nd its attachments is taken into account when shooting
- _**ShootSound**_, _**LastShootSound**_, _**SuppressedShootSound**_, _**ReloadSound**_, _**SecondaryShootSound**_ (from gun attachment) are played
- when using CustomNPC's projectiles in the ranged slot like Kunai stats will be automatically updated
- when using CustomNPC's ranged weapons in the main weapon slot like staff, slingshot, musket, guns, machine gun, musket, stats will be automatically updated
<br>
<ins>When button set to "No", ranged stats from NPC's stats tab will be used as follows:</ins>
</br>
- accuracy from stats tab translated to a _**Spread**_ value for flan's bullets: bullet spread = 3 * (20D - (accuracy / 5D)) as long as bullet spread >= 0
- min/max reload time, burst count and shot count read from stats tab as usual
- fire sound read from stats tab as usual + reload sound for all held Flan's guns (read from _**ReloadSound**_)
<br>

3. MeleeStats Button in NPC inventory (when set to "Yes"):
- melee damage for held weapons (vanilla weapons as well as Flan's weapons) is automatically set
- fire aspect enchantment is automatically set
- _**MeleeTime**_ applies to melee attack speed of NPC
- when 2 weapons are held, the melee stats of the better of the two are taken into account
<br>

4. ArmorStats Button in NPC inventory (when set to "Yes"):
- resistances are updated for Flan's mod armours following the value of _**Defence**_, _**DamageReduction**_ or _**OtherDefence**_. 
- _**BulletDefence**_ is used for projectile resistance if present
- resistances are updated for vanilla armours following the rule: resistance in % = armor points * 4
- Protection, Projectile Protection and Blast Projection Enchantments are taken into account
- _**NegateFallDamage**_ sets NPC's noFallDamage parameter
- _**FireResistance**_ sets NPC's immuneToFire parameter
- _**WaterBreathing**_ sets NPC's drowningType parameter
<br>

5. NPC's resistance / damage reduction :
- Flan's melee damage taken into account in NPC's resistance to melee attacks
- Flan's bullets and grenades damage taken into account in NPC's resistance to projectiles
- Flan's explosion damage taken into account in NPC's resistance to explosions
<br>

6. _**MoveSpeedModifier**_, _**KnockbackReduction**_ or _**KnockbackModifier**_ are always taken into account
<br>

### Default Stats:
* NPC's attackStrength set to 1 by default (like the player)
* NPC's aggroRange set to 64 by default
* NPC's rangedRange set to 64 by default
* NPC's aimWhileShooting set to true by default

### Client Side Settings:
* Flan's Armours adapt to all NPC animations (Hugging, Crawling, etc) and puppet role
* NPC's animation set to HUG instead of AIMING when holding a Flan's Mod gun in left hand
* Flan's Shooting, Melee and Reload animations on NPCs


## New Features in 3.1:

### Stats:
* _**DamageVsVehicles**_ applies to NPC Vehicles and _**DamageVsPlanes**_ applies to NPC Planes
* By default, MeleeStats, RangedStats and ArmorStats Buttons are set to "Yes"

### Client Side Settings:
* Configurable ignore frustrum check (properties in config file)