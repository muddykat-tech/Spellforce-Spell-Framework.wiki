# Cheatsheet

**1. Before you start**
* You should create a new Spell Type for the Hammer Throw spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* Edit lua-scripts to register custom building assets 

**2. Mod Registration Phase**
* Register a building within the framework
* Make the game engine hook custom building

**3. Implementing common handlers**
* Create Spell Type Handler which links Spell Type to respective Spell Job
* Create Spell Effect Handler which governs spell logic
* Create Building Done Handler which attaches garrison unit to tower to make it shooting enemies
* Create Single Target AI Handler which makes the tower unit attack enemies with Hammer Throw spell


# Before you start


Before you start working on your code, we recommend that you complete the following steps:

* You should create a new Spell Type for the Hammer Throw spell in GameData.cff.

* You should create at least one spell using the new Spell Type.

* You should link the new spell to an existing scroll or create the new spell scroll for this.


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

The On Hit handler is registered with the `linkOnHitHandler` function of registration API. The last argument can take values from _PHASE_0_ to _PHASE_5_. We recommend to use the phase 4 or phase 5 for the Iceblade, because we want to bypass only armor rating with our spell. We don't want to interrupt the other spells which also affect the damage.

The Spell Type handler will remain the same as for previous persistent spells we made. We must link the Spell Type with its Spell Job and initialize the XData key within the spell which controls spell ticks counter.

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