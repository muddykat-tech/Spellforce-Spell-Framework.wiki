This page provides an overview of Spellforce Framework functions and types which you could use to manipulate all existing spells, both standard and custom. 

These functions are mostly stored within the `sf_spell_functions.h` header file. Please, note that you don't need to include this header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

# Types

**Disclaimer:** 

We managed to reverse engineer the most important parameters for the framework functionality, but many fields still require additional researching. Even though some structures operate tens of fields, it will be unhandy to list every of them. For the sake of clarity, we list here only the fields which purpose is clear, or at least is somewhat understandable for us.

## SF_GdSpell

This structure is used to store a single specific instance of a spell. It uses the such parameters as

|Type|Member|Description|
|-------------|-------------|-------------|
|uint16_t|DLLNode|The spell starting node within engine classes. This value can be used to terminate a spell, when conventional stopping is impossible.|
|uint8_t|flags|The variable used to store spell flags. The flags are used to alternate the spell behavior, usually adding new functions at the cost of game performance.|
|uint16_t|spell_job|The spell job ID. The spell job determines the spell logic. This number is used to link Spell Type and Spell Effect handlers to each other.|
|uint16_t|spell_id|The spell effect ID. The spell effect determines spell's variable parameters such as damage, spell duration, range, etc.|
|uint16_t|spell_line|The spell type ID. The spell type determines the general behavior of the spell (e. g. Fireburst, Healing, Shelter and so on). |
|uint16_t|to_do_count|This value determines the remaining amount of internal game ticks for which the Spell Effect handler of a given spell won't be triggered. This value is used to optimize the behavior of spells designed to last for a specific duration.|
|SF_CGdTargetData|source|The spell source (commonly it's a spell caster) entity data. It stores the entity type (figure, building or object), the entity index and the entity's X-Y coordinates in game world.|
|SF_CGdTargetData|target|The spell target entity data. It stores entity type (figure, building or object), entity index and entity X-Y coordinates in game world.|
|uint16_t|xdata_key|The current usage is unknown.|

## SF_CGdSpell
This type is used to store the global object which a specific instance of a spell belongs to. The variable of this type is usually received with majority of Spell handlers at the moment when they're triggered. The global object passes pointers to various game objects, including list of active spells, player controls, figure affected with a spell and figure jobs, but not limited by them. The spell global object possesses the following parameters:

|Type|Member|Description|
|-------------|-------------|-------------|
|OpaqueClass|AutoClass14|Used by game engine to make random rolls.|
|**Array**[800] of SF_GdSpell|active_spell_list|The roster of every spell currently active in the game world.|
|*SF_CGdBuilding|CGdBuilding|The pointer to the buildings global object.|
|*SF_CGDEffect|SF_CGdEffect|The pointer to the effects global object.|
|*SF_CGdFigure|SF_CGdFigure|The pointer to the figure global object.|
|*SF_CGdFigureToolbox|SF_CGdFigureToolBox|The pointer to the figure toolbox global object.|
|*SF_CGdWorld|SF_CGdWorld|The pointer to the world global object.|
|*SF_CGdWorldToolBox|SF_CGdWorldToolBox|The pointer to the world toolbox global object.|
|void|unkn2|Not much is known about this, but this parameter seems to be somehow used as the first parameter for `getChanceToResistSpell`.|

## SF_CGdResourceSpell

The variables of this type are used to store the spell data (spell parameters) loaded from the _GameData.cff_ file. This structure possesses the following elements:

|Type|Member|Description|
|-------------|-------------|-------------|
|uint16_t|spell_id|The spell effect ID. The spell effect determines spell's variable parameters such as damage, spell duration, range, etc.|
|uint16_t|spell_line_id|The spell type ID. The spell type determines the general behavior of the spell (e. g. Fireburst, Healing, Shelter and so on).|
|Array[12] of uint8_t|skill_requirements|Skill requirements of the spell corresponding to all 12 skills.|
|uint16_t|mana_cost|The spell mana cost.|
|uint32_t|cast_time|The spell casting time in milliseconds.|
|uint32_t|recast_time|The amount of time that must pass before the spell can be cast again.|
|uint16_t|min_range|The minimum range of the spell in game units.|
|uint16_t|max_range|The maximum range of the spell in game units.|
|uint8_t|cast_type1|Target faction of the spell (allies, enemies, others).|
|uint8_t|cast_type2|Target type of the spell (figure, building, object, area of effect, entire world).|
|uint32_t|params[10]|Spell parameters such as damage, spell radius, amount of ticks, time between ticks, etc. |
|uint16_t|effect_power|<>|
|uint16_t|effect_range|The range of the spell's subeffect.|

## SF_SpellEffectInfo
This type is used to group spell effect ID and spell job ID in a single variable. This presentation of data is required by some functions, e. g. `getChanceToResistSpell`. This structure possesses two parameters:

|Type|Member|Description|
|-------------|-------------|-------------|
|uint16_t|spell_job|The spell job ID. The spell job determines the spell logic. This number is used to link Spell Type and Spell Effect handlers to each other.|
|uint16_t|spell_id|The spell effect ID. The spell effect determines spell's variable parameters such as damage, spell duration, range, etc.|

# Functions

## Function_name
**Function Signature:**

**Example Usage:**

[To the top.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SFSF%3A-Spell-Functions-%28Under-construction%29/#types)

# Enums

## kGdSpellLine

```
    kGdSpellLineFireBurst = 1,
    kGdSpellLineHealing = 2,
    kGdSpellLineDeath = 3,
    kGdSpellLineSlowness = 4,
    kGdSpellLinePoison = 5,
    kGdSpellLineInvulnerability = 6,
    kGdSpellLineCurePoison = 7,
    kGdSpellLineFreeze = 9,
    kGdSpellLineFog = 10,
// ...
/// 241 enums in total
```

[To the top.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SFSF%3A-Spell-Functions-%28Under-construction%29/#types)

## SpellFlagKey

```
    CHECK_SPELLS_BEFORE_CHECK_BATTLE = 0x04,
    CHECK_SPELLS_BEFORE_JOB2 = 0x02,
    UNFREEZE = 0x1
```
[To the top.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SFSF%3A-Spell-Functions-%28Under-construction%29/#types)

## SpellDataKey

Below listed XData keys which can be used to control parameters and behavior of the specific spell instance.

```
    EFFECT_EFFECT_INDEX = 0x06,
    EFFECT_SPELL_INDEX = 0x11,
    EFFECT_SPELL_ID = 0x09,
    EFFECT_ENTITY_INDEX2 = 0x1A,
    EFFECT_SUBSPELL_ID = 0x1C,
    EFFECT_PHYSICAL_DAMAGE = 0x1E,
    EFFECT_ENTITY_INDEX = 0x2F,
    EFFECT_ENTITY_INDEX3 = 0x2D,
    EFFECT_ENTITY_TYPE = 0x30,
    EFFECT_ENTITY_TYPE2 = 0x13,
    EFFECT_DO_NOT_ADD_SUBSPELL = 0x33,
    SPELL_TICK_COUNT_AUX = 0x05,
    SPELL_TICK_COUNT = 0x12,
    SPELL_DOUBLE_DAMAGE = 0x26,
    SPELL_TARGET = 0x33,
    SPELL_PESTILENCE_DAMAGE = 0x0E,
    SPELL_STAT_MUL_MODIFIER = 0x0A,
    SPELL_STAT_MUL_MODIFIER2 = 0x27,
    SPELL_STAT_MUL_MODIFIER3 = 0x2B,
    SPELL_STAT_MUL_MODIFIER4 = 0x2C,
    SPELL_CONSERVATION_SHIELD = 0x0B
```

[To the top.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SFSF%3A-Spell-Functions-%28Under-construction%29/#types)

## SpellDamagePhase

```
    PRE,
    DEFAULT,
    POST,
    COUNT
```

[To the top.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SFSF%3A-Spell-Functions-%28Under-construction%29/#types)

# Glossary

Here will come the glossary of most commonly used objects, parameters and values (WIP).

Spell ID
Spell Line
Spell Job
Spell Info
To Do Count
Spell

[To the top.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SFSF%3A-Spell-Functions-%28Under-construction%29/#types)

