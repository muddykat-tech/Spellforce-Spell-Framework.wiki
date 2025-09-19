This chapter explains how to initialize a custom tower and assign it a custom AI. Each building requires game data defining its stats, abilities, resource costs and appearance. Since the game engine supports a maximum of 213 buildings, adding new ones requires using workaround methods. This section details the necessary data and the process for integrating a custom building into the game.



# Assets

The building appearance is assembled of three kinds of assets: 3D model, textures, animations. The assets should be placed in folders `mesh`, `texture`, `animation` within the Spellforce main folder respectively.

The dwarf tower assets can be downloaded in [example folder.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/indev/examples/dwarf_tower/assets.7z)

# JSON

The building game data can be represented as JSON file. It contains building parameters, and its collisions. The most convenient way to create JSON is to get template, and customize it according to mod needs.

The json template containing necessary building game data can be downloaded [there](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/indev/assets/sfsf/Spellforce%20Spell%20Framework/buildings/test_building.json).

The JSON possesses following fields:

| Field       | Description | Acceptable values |
| ----------- | ----------- | ----------- |
| building_required      | Title       |
| can_enter   | Text        |

# Lua Scripts

The scripts which register game objects are stored complied within game files. However, if you've downloaded the Spellforce beta version, there will be a folder called `modding` within the Spellforce main folder. This folder contains decompiled scripts. Those scripts can be edited in order add new models, animations, spell visual effects and so on. 

Open the `modding` folder and then the `\object` subfolder. Open `object_effect_register.lua` inside of it. Scroll to the bottom and add the following lines. 

```lua
SpellEffect
{
  line = 249, -- kGdSpellLineHammerThrow --
  resolve = "NoEffect",
  hit = "ThrowHammerTower"
}
```
Then you should open `object_effect_test.lua` in the same folder. Scroll down and add the following lines to it.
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

Then you should open the `modding\script` folder and find file named `sql_building.lua` inside. Scroll its down and add the following line below the "blade tower" numbered 213.
```sql
[214] = {mesh={"building_dwarf_tower_hammer", }, selectionscaling=5},
```
This line would link the building with its model. The mesh name should match the mesh filename spelled without .msb extension.

# GameData.cff