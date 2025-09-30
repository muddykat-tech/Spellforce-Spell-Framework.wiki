This chapter explains how to create necessary game data and add assets for the custom building. Each building requires game data defining its stats, abilities, resource costs and appearance. Since the most of slots which are loaded from *GameData.cff* are taken by vanilla buildings, adding new ones requires using workaround methods. This section details the necessary data and the process for integrating a custom building into the game.



# Adding Assets

The building appearance is assembled of three kinds of assets: 3D model, textures, animations. The assets should be placed in folders `mesh`, `texture`, `animation` within the Spellforce main folder respectively.

The handful set of assets designed specifically for this example can be downloaded [here.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/indev/examples/dwarf_tower/assets.7z)

# Making JSON for building parameters

The building game data can be represented as JSON file. It contains building parameters, and its collisions. The most convenient way to create JSON is to get template, and customize it according to mod needs.

The json template containing necessary building game data can be downloaded [there](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/indev/assets/sfsf/Spellforce%20Spell%20Framework/buildings/test_building.json).

The JSON possesses following fields:

| Field       | Description | Acceptable values |
| ----------- | ----------- | ----------- |
| building_required      | The ID of building which you must have built before in order to construct. Vanilla buildings within *GameData.cff* occupy numbers in range 1-213, and custom buildings can have any number higher than that, provided this number isn't already taken.__*__       | Integer in the range 214-256 |
| can_enter   | This boolean defines whether units can enter the building.        | True if unit is allowed to enter into the building. |
| center_x      | The center of model rotation along X axis. Also it's position of the worker if it's attached to building.  **NB:** Must be outside of any collision polygons, otherwise the building gets inaccessible.       |
| center_y  | The center of model rotation along Y axis. Also it's the position of the worker if it's attached to building.  **NB:** Must be outside of any collision polygons, otherwise the building gets inaccessible.      |
| collision_count      | The amount of polygons determining the building's collision. The building can no more than 5 collision polygons | Integer in range 0..5 |
| Collisions  | This field contains an array of coordinates (points) that outline the collision boundary of the buildings.  | Array of points defined with X, Y values represented as integers. Also, "collisions" object has got "shadow" property which accepts values "true" or "false". |
| description_id | The ID of a text data record that stores building description. | Integer |
| flags | | Integer |
| health | The building maximum amount of health. | Integer in range 1-32767 |
| id | The building ID. Should be anything above 213, since range 1-213 is occupied by vanilla buildings. | Integer in the range 214-256 | 
| name_id | The ID of a text data record that stores building name. | Integer |
| race | The ID of a faction to which the building belongs to. More IDs can be checked with GameData editor in section 2022 "Race stats" | 1 - humans, 2 - dwarves, 3 - elves, 4 - trolls, 5 - orcs, 6 - dark elves. |
| resources | An object containing array of resources called "list" and an integer field "number" which determines the number of resource types necessary to construct the building. |
| resources.list | Array of type-amount pairs containing data of required resources. | ```"resources": { list: [ { "amount": 200, "type": stone } ], "number": 1  }```  |
| resources.list[n].type | The json string representing type of resource that is required to construct the building | Possible types are "stone", "food", "wood", "iron", "moonsilver", "aria", "lenya"  |
| resources.list[n].amount | The json integer representing amount of resource of specified type that is required to construct the building. | Integer |
| resources.number |  An amount of resource types which are required to construct the building. |
| slot_count | An amount of units which can enter the tower | Integer in range 0-256 |

__*__ Building slots are 35, 50, 54, 97, 101, 105 are free. Building slot 37 is registered for "Elf Druid Guild" but is unused too, since it can't be constructed by workers of the faction (3, elves) it is assigned to and its model is archer tower put there only as placeholder. 

# Editing GameData.cff

## Making a spell

In fact, the tower projectiles are simulated with spells. To make the Dwarf Tower, you have to create a custom spell that works against a single target. Let's call it Hammer Throw, because the tower we're making is going to garrison dwarven hammer-thrower.

In more details creating a custom spell is explained in [Chapter 0](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/Chapter-0:-Build-environment#creating-a-new-spell), section **Creating new spell.**

You should repeat steps from there, aside from that you don't need to create a scroll carrying this spell, since we don't need to make this spell usable by player character. 

Declare new Spell Type for Hammer Throw. Assign it flags, type and range as on the screenshot. 

<img width="731" height="229" alt="image" src="https://github.com/user-attachments/assets/ca27c1d4-5b61-4921-8445-c9c4fdf645a6" />

Then you should create respective spell for newly created Spell Type. It should have Requirements 1 fields set as **7** and **1** and **5**. Faction **1** stands for enemy, Target type **1** stands for a single figure.

Casting time and recast time determines the tower's attack speed.

Mana cost must be set to **0**, otherwise tower attacks would become inconsistent. This value can be experimented with, but it's better to put it as **0** currently for the sake of simplicity.

Effect power should be set to 100.

Parameter 0 is the only custom parameter the spell has. It stands for spell base damage before armor reduction is applied. 

You can consult with the screenshot below to check whether every parameter is set correctly.

<img width="920" height="561" alt="image" src="https://github.com/user-attachments/assets/086e81de-cb11-4658-a034-a920f5c22aca" />

The spell is ready for use. Now it must be added to a unit, which is going to control tower's AI.

## Making tower unit

When a tower is built in Spellforce, it gets assigned with a unit which runs its AI. The unit decides which target to attack and when with the spell that is made to simulate tower projectile.

The Spellforce unit is built from two main records, which are held in sections *2024, Unit general data/link with unit stats* and *2005, Unit/hero stats*. Unit general data defines unit equipment and spells, and appearance, and Unit stats define unit parameters such as Strength, Agility, Intelligence, etc. 

Because the unit is going to exist in game only virtually, and it's only purpose to cast spells, it will be enough to duplicate any of vanilla tower units. You can filter them among other units with search field. Open section *2025 Unit/hero stats*, enter searching word "Tower", pick "Text" group and then press "New search" button.

<img width="582" height="978" alt="image" src="https://github.com/user-attachments/assets/260bec93-bb91-4567-87c6-8c462b6ec99c" />

The editor will show all tower units which exist in game. Select any stats and press "copy" button.

<img width="920" height="561" alt="image" src="https://github.com/user-attachments/assets/820a9086-a483-40f7-ac01-976f6ca43289" />

Then click "Clear search" and press "Add button" which will be highlighted yellow, because there is a unit in clipboard. It will create unit which already has got stats, so you won't need to manually fill every parameter. 

Replace new unit's Race ID with number 2 which stands for Dwarves faction.

<img width="920" height="561" alt="image" src="https://github.com/user-attachments/assets/206c210f-bf2a-4075-adca-1ec7b9ac8735" />

When we've got unit stats, let's proceed to the section *2024, Unit general data/link with unit stats*. Copy-paste any suitable unit and edit *Unit stats ID* field to match with the index of stats which you've made before.

For this example unit stats list has ID **2964**, and the unit has ID **2997** (vanilla units belong to range 1-2996).

<img width="920" height="561" alt="image" src="https://github.com/user-attachments/assets/f2bd071a-5f47-4f5c-be69-b663cfab1d78" />

Then you should go to the Unit's Equipment tab and edit it accordingly.

<img width="851" height="390" alt="image" src="https://github.com/user-attachments/assets/1fb89173-c7b7-4334-a0fd-1bd8fae588e6" />

Don't mind it having human right hand, there is no right hand made specially for dwarves. All dwarven units are using human hands. 

Edit the equipment and go back to unit's general data. 

<img width="920" height="561" alt="image" src="https://github.com/user-attachments/assets/f2bd071a-5f47-4f5c-be69-b663cfab1d78" />

After that you should go to Unit Spells tab.

<img width="822" height="364" alt="image" src="https://github.com/user-attachments/assets/b7ffd1a4-f735-45e9-bc68-c18858ec35b1" />

Select the empty record and change Spell ID there to index of a spell created before. In this example, it is numbered **3553** for example.

The unit it's ready. Mark down its ID somewhere, because you'll need to reference it in mod's code to attach the unit to the tower as part of Building Done handler.


## Making building project

# Registering Building and Unit

The scripts which register game objects are stored complied within game files. However, if you've downloaded the Spellforce beta version, there will be a folder called `modding` within the Spellforce main folder. This folder contains decompiled scripts. Those scripts can be edited in order add new models, animations, spell visual effects and so on. 

Then you should open the `modding\script` folder and find file named `sql_building.lua` inside. Scroll its down and add the following line below the "blade tower" numbered 213.
```lua
[222] = {mesh={"building_dwarf_hammer_tower", "building_dwarf_forge_decal", "building_dwarf_forge_frame", }, selectionscaling=3},
```
This line would assign the building its unique ID, as well as link the building with its model. The number in square brackets must be 214 or higher, because IDs in 1-213 range are used by vanilla buildings (except slots 35, 50, 54, 97, 101, 105 and 37 as explained above). 

The mesh name should match the mesh filename spelled without .msb extension.

Selection scaling essentially can be anything below 20. The number can go higher, but it would make the building overtly big.

Find file name `sql_unit.lua` inside. Navigate down and add the following line below "Bergteufel" numbered 2996:

```lua
[2997] = {r=255, g=255, b=255, a=255, name="AI dwarf hammer thrower (DO NOT PLACE)"},
```

Number 2997 corresponds to ID of the unit which is going to be attached to the tower. If you have mods which add custom units to the game, then this number can be any other. It's only important for it to match with the Dwarf Hammer Thrower within *GameData.cff*.

# Registering Spell Visual Effect

Open the `modding` folder and then the `\object` subfolder. Open `object_effect_register.lua` inside of it. Find the line `SpellEffect{line=kGdSpellLineWaveOfIce,			cast="CastIce",		resolve="ResolveIce",				projectile="WaveIce"}` and place the following lines below it: 

```lua
SpellEffect
{
  line = 249, -- kGdSpellLineHammerThrow --
  resolve = "NoEffect",
  hit = "ThrowHammerTower"
}
```
This would associate specific Spell Type (line = 249) with visual effect.

Then you should open `object_effect_test.lua` in the same folder. Scroll down and insert the following lines below.
```lua
NewMovie(1)
Translation { min = {0,0,0} }
GlobalTrail{buffer=0.03, range=0.03, trail=1}
Color{max=0, range=0.3, trail=1}
Scale{min=1.5}
Rotation{  axis = "x",  min = -90,  direction = 0}
Rotation{  axis = "x",  max = -360,  range = 0.3 }
Rotation{  min = 90,  direction = 0}
NewObject{mesh=flics.hammer,  movie=pMovie, restriction=kDrwCsProjectile, bone=kDrwBoneChest, bonesource="Shoot", boundingradius=30, shadow=1}
EffectSave("ThrowHammerTower")
```

Those lines determine the visual effect which was linked to Spell Type governing Hammer Throw in previous paragraph.



