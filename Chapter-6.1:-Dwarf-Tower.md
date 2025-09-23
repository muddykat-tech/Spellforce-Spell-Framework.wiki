# Cheatsheet

**1. Before you start**
* You should create a new Spell Type for the Hammer Throw spell in _GameData.cff_
* You should create at least one spell using the new Spell Type
* You should create a unit which will be assigned to a custom tower to run its AI. This unit can be duplicated from one of vanilla units assigned to watchtowers
* You should add Hammer Throw spell to this unit's spell-list
* You should create or download 3D assets for the tower
* You should create JSON file representing tower game data
* You should create a project (a scroll) that can be used by dwarf workers to construct the tower
* Edit lua-scripts to register building assets
* Edit lua-scripts to register tower unit
* Edit lua-scripts to register Hammer Throw visual effect

**2. Mod Registration Phase**
* Register a building within the framework
* Link the custom building with its game data in JSON file

**3. Implementing common handlers**
* Create Spell Type Handler which links Spell Type to respective Spell Job
* Create Spell Effect Handler which governs spell logic
* Create Building Done Handler which attaches garrison unit to tower to make it shooting enemies
* Create Single Target AI Handler which makes the attached unit attack enemies with Hammer Throw spell


# Before you start

In this chapter we'll learn how to make a custom building. It's a bit unusual chapter, because before we've been only creating new spell effects or alternating vanilla spells. However, adding custom buildings is also possible with the Spellforce Framework.

For this example we're going to create a custom tower for the Dwarves race. The tower throws hammers at nearby enemies, and we're going to tweak its AI a little bit: the tower will cherry-pick a target with the lowest health and finish them first. 

Also, this example is still going to be related with making custom spells, because in Spellforce tower projectiles are simulated with attacking spells in most cases. Hence, we would need to create custom spell type and a spell which deals damage to the target. The damage will have type physical, so we'd also learn how to simulate physical attacks when they're actually made with spell.

Creating custom building requires a lot of preparatory work made with `GameData.cff` and with other game files.  We recommend to visit [the second part of this chapter](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/Chapter-6.2:-Creating-Custom-Building) where all necessary steps are explained.

In short, in order to add a custom building to the game you need to complete the following steps:

* You should create a new Spell Type for the Hammer Throw spell in GameData.cff

* You should create at least one spell using the new Spell Type

* You should reserve a number for custom building type. This number can be anything in range 214-256. In this example we'll use 214 as the ID of Dwarf Tower

* You should download or create 3D-model for the tower

* You should register assets within lua scripts

* You should make JSON file representing custom building game data

* You should create a project that can be used by a worker in order to construct dwarf tower

* You should create (duplicate from vanilla units assigned to towers) a unit that will run dwarf tower AI in GameData.cff

Because it's a lot of tedious and soporific work, you can simply obtain necessary files here (sorry, not yet). Also we've prepared game data dependency which you can simply merge with GameData.cff and get spell, project and a unit altogether. Please, make sure there are no conflicts with other mods when merging the files.

# Coding part



## Initialization

The initialization follows virtually the same template as before. You should make the initial declarations (announce global variables for the framework structures, make macros for custom Spell Type and Spell Job) and create three main functions such as `DllMain`, `RegisterMod` and `InitModule`. To ease the job, you could use the default spell template from the repository [here.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples/examples/template/spellforce_template.cpp)




The section of `InitModule` function with handlers linking will look like this:

```
    SFSpell *dwarf_hammer_tower_spell = registrationAPI->registerSpell(DWARF_HAMMER_TOWER_LINE);
    SFBuilding *dwarf_tower = registrationAPI->registerBuilding(214);

    registrationAPI->linkBuildingJSON(dwarf_tower, "dwarf_tower_hammer"); // we pass filename without extension, '.json' is appended automatically
    registrationAPI->linkTypeHandler(dwarf_hammer_tower_spell, &dwarf_hammer_tower_type_handler);
    registrationAPI->linkEffectHandler(dwarf_hammer_tower_spell, DWARF_HAMMER_TOWER_JOB, &dwarf_hammer_tower_effect_handler);
    registrationAPI->linkEndHandler(dwarf_hammer_tower_spell, &dwarf_hammer_tower_end_handler);
    registrationAPI->linkSingleTargetAIHandler(dwarf_hammer_tower_spell, &dwarf_hammer_tower_ai_handler);
    registrationAPI->linkBuildingDoneHandler(dwarf_tower, &dwarf_hammer_tower_done_handler);
```


The Spell Type handler is going to be the simplest handler ever amongst the handlers we've created before. Because the spell is instant, we don't have to initialize its any data. We only have to associate the instance of a spell with respective Spell Job. After that, the handler is done.

```
void __thiscall dwarf_hammer_tower_type_handler(SF_CGdSpell *_this, uint16_t spell_index)`
{
    _this->active_spell_list[spell_index].spell_job = DWARF_HAMMER_TOWER_JOB;
}
```


## Common logic

### Spell Effect handler


### Spell End handler

The Spell End handler is nothing special, since the spell is instant. We remove DLL node and terminate the effect manually in case it somehow managed to not get finished as part of Spell Effect handler.

```
void __thiscall dwarf_hammer_tower_end_handler(SF_CGdSpell *_this, uint16_t spell_index)
{
    spellAPI->removeDLLNode(_this, spell_index);
    spellAPI->setEffectDone(_this, spell_index, 0);
}
```

### Building done handler

buildingAPI->attachTowerUnit(_this, building_index, 0xbb5);



The full source code of this example can be downloaded [here]().