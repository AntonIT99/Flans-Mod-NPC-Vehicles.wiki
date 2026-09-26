## Page may be outdated but still has lots of good information.

## New Features in 6.0:

### Resistance Settings:
**Damage Vulnerabilities:** To simulate armor penetration. If you input 10 for example, 
it means only damage sources greater or equal to 10 will do damage to the entity. 
Damage smaller than 10 will be ignored.
This prevents small caliber weapons (like MGs) from dealing damage to strongly armored vehicles
they should not be able to penetrate.

### Display:
* Button to disable red hurt effect

## New Features in 5.0:

### Display:
* Buttons in Display Tab to enable/disable Flan's Shooting, Melee and Reload animations on NPCs

## New Features in 4.0:

### Stats:

<ins>1. Damage vs entities:</ins> 
- _**DamageVsVehicles**_ applies to NPC Vehicles and _**DamageVsPlanes**_ applies to NPC Planes
- By default, projectile base damage is 1. The total damage value is: base damage * multiplier vs Vehicle/Plane/Living (defined in Flan's bullet files)

<ins>2. Vehicle Button in NPC inventory (when set to "Yes"):</ins>
- Stats read from Flan's vehicle/plane/aagun item in main hand slot in NPC's inventory
- NPC's health updated with the health points of the vehicle/plane's part which has the most health points (usually it's the "core" part but it could be also the "turret" for tanks)
- _**DamageMultiplierPrimary**_ taken into account when shooting
- _**BulletSpeed**_ taken into account when shooting
- _**BulletSpread**_ taken into account when shooting
- _**ShootDelayPrimary**_, _**RoundsPerMinPrimary**_, _**ShellDelay**_, _**BombDelay**_ taken into account when shooting
- _**ShootSound**_, _**ShootMainSound**_, _**ShootSoundPrimary**_, _**ShellSound**_ or _**BombSound**_ is played when shooting
- _**EngineSound**_ / _**PropSound**_ set to NPC's "step sound" and _**EngineSoundLength**_ / _**PropSoundLength**_, _**EngineSoundRange**_ taken into account
- _**ShootReloadSound**_ is played when reloading
- for aagun items, _**Damage**_, _**Accuracy**_, _**ShootDelay**_, _**ReloadTime**_, _**ShootSound**_, _**ReloadSound**_ taken into account
- NPC's knockback resistance set to 100%


### Client Side Settings:
* Configurable ignore frustrum check (properties in config file): "ignore frustrum check" allows to render an entity even if its hitbox is not in your Field of View
* More Models animations (turret, tracks, wheels, propellers, doors)
* Model specific shooting points and shooting particles
* Yaw rotation when standing still speed depends on the vehicle. Heavy vehicles have a slower rotation. (However rotation speed is not applied when the entity is moving)
<br>

## New Features in 3.0:

### General:
* NPC can shoot Flan's bullets and grenades when shootable item in ranged slot in NPC's inventory
* When an NPC holds 2 Flan's guns, it will shoot for each burst the number of bullets of the first gun + the number of bullets of the second gun
* NPC can shoot potions, xp bottles, eggs and fireworks
<br>

### Stats:

<ins>1. Flan's projectile Damage:</ins>
- _**Damage**_ from Flan's bullets and grenades is always taken into account (but not displayed in the GUI)
<br>

<ins>2. Ranged Button in NPC inventory (when set to "Yes"):</ins>
- When button set to "Yes", guns and ammo values will be automatically input in NPC's stats tab. However stats values will not be read from the NPC's 
GUI but directly from Flan's Mod instead.
- _**Damage**_ from Flan's held gun and its attachments is taken into account when shooting
- _**BulletSpeed**_ from Flan's held gun and its attachments is taken into account when shooting
- _**Spread**_ from Flan's held gun and its attachments is taken into account when shooting
- _**ShootSound**_, _**LastShootSound**_, _**SuppressedShootSound**_, _**ReloadSound**_, _**SecondaryShootSound**_ (from gun attachment) are played
- when using CustomNPC's projectiles in the ranged slot like Kunai stats will be automatically updated
- when using CustomNPC's ranged weapons in the main weapon slot like staff, slingshot, musket, guns, machine gun, musket, stats will be automatically updated\

<ins>3. Ranged Button in NPC inventory (when set to "No"):</ins>
- accuracy from stats tab translated to a _**Spread**_ value for flan's bullets: bullet spread = 3 * (20 - (accuracy / 5)) as long as bullet spread >= 0
- min/max reload time, burst count and shot count read from stats tab as usual
- fire sound read from stats tab as usual + reload sound for all held Flan's guns (read from _**ReloadSound**_)
<br>

<ins>4. Melee Button in NPC inventory (when set to "Yes"):</ins>
- melee damage for held weapons (vanilla weapons as well as Flan's weapons) is automatically set
- fire aspect enchantment is automatically set
- _**MeleeTime**_ applies to melee attack speed of NPC
- when 2 weapons are held, the melee stats of the better of the two are taken into account
<br>

<ins>5. Armor Button in NPC inventory (when set to "Yes"):</ins>
- resistances are updated for Flan's mod armours following the value of _**Defence**_, _**DamageReduction**_ or _**OtherDefence**_. 
- _**BulletDefence**_ is used for projectile resistance if present
- resistances are updated for vanilla armours following the rule: resistance in % = armor points * 4
- Protection, Projectile Protection and Blast Projection Enchantments are taken into account
- _**NegateFallDamage**_ sets NPC's noFallDamage parameter
- _**FireResistance**_ sets NPC's immuneToFire parameter
- _**WaterBreathing**_ sets NPC's drowningType parameter
<br>

<ins>6. NPC's resistance / damage reduction:</ins>
- Flan's melee damage taken into account in NPC's resistance to melee attacks
- Flan's bullets and grenades damage taken into account in NPC's resistance to projectiles
- Flan's explosion damage taken into account in NPC's resistance to explosions
<br>

<ins>7. Following from Flan's Mod Armors always applies:</ins>
- _**MoveSpeedModifier**_
- _**KnockbackReduction**_ or _**KnockbackModifier**_
<br>

### Default Stats:
* NPC's attackStrength set to 1 by default (like the player)
* NPC's aggroRange set to 64 by default
* NPC's rangedRange set to 64 by default
* NPC's aimWhileShooting set to true by default
<br>

### Client Side Settings:
* Flan's Armours adapt to all NPC animations (Hugging, Crawling, etc) and puppet role
* NPC's animation set to HUG instead of AIMING when holding a Flan's Mod gun in left hand
* Flan's Shooting, Melee and Reload animations on NPCs
<br>
