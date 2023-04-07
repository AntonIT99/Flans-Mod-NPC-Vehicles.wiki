Welcome to the Flan's Mod NPC Vehicles wiki!

## New Features in 3.0:

General:
* NPC can shoot Flan's bullets and grenades when shootable item in ranged slot in NPC's inventory
* When an NPC holds 2 Flan's guns, it will shoot for each burst the number of bullets of the first gun + the number of bullets of the second gun
* NPC can shoot potions, xp bottles, eggs and fireworks

Stats:
* _**Damage**_ from Flan's bullets and grenades is always taken into account
* RangedStats Button in NPC inventory:
- When button set to yes, ranged stats in NPC's stats tab are ignored. Stats will be read from Flan's Mod instead.
   _**Damage**_ from Flan's held gun and its attachments is taken into account when shooting
   _**BulletSpeed**_ from Flan's held gun nd its attachments is taken into account when shooting
   Fire and reload sounds are read from gun .txt file
- When button set to no, ranged stats in NPC's stats tab will be used as follows:
   fire sound
* MeleeStats Button in NPC inventory:
- melee damage for held weapons (vanilla weapons as well as Flan's weapons) is automatically set
- fire aspect enchantment is automatically set
- _**MeleeTime**_ applies to melee attack speed of NPC
- when 2 weapons are held, the melee stats of the better of the two are taken into account
* ArmorStats Button in NPC inventory:
- 

Client Side Settings:
* Flan's Armours adapt to all NPC animations (Hugging, Crawling, etc) and puppet role
* NPC's animation set to HUG instead of AIMING when holding a Flan's Mod gun in left hand
* Flan's Shooting, Melee and Reload animations on NPCs
* Last shot recognized


## New Features in 3.1:

Stats:
* _**DamageVsVehicles**_ applies to NPC Vehicles and _**DamageVsPlanes**_ applies to NPC Planes
* By default, MeleeStats, RangedStats and ArmorStats Buttons are set to "Yes"

Client Side Settings:
* Configurable ignore frustrum check (properties in config file)