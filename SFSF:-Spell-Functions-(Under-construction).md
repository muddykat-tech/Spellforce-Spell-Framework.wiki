This page provides an overview of Spellforce Framework functions and types which you could use to manipulate all existing spells, both standard and custom. 

These functions are mostly stored within the `sf_spell_functions.h` header file. Please, note that you don't need to include this header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

# Types
## SF_GdSpell

This structure is used to store a single specific instance of a spell. It uses the such parameters as

|Type|Member|Description|
|-------------|-------------|-------------|
|uint16_t|DLLNode|The spell starting node within engine classes. This value can be used to stop a spell.|
|uint8_t|flags|The variable used to store spell flags. The flags are used to alternate the spell behavior, usually adding new functions at the cost of game performance.|
|uint16_t|spell_job|The spell job ID. The spell job determines the spell logic. This number is used to link Spell Type and Spell Effect handlers to each other.|
|uint16_t|spell_id|The spell effect ID. The spell effect determines spell's variable parameters such as damage, spell duration, range, etc.|
|uint16_t|spell_line|The spell type ID. The spell type determines the general behavior of the spell (e. g. Fireburst, Healing, Shelter and so on). |
|uint16_t|to_do_count|this value specifies the number of internal game ticks for which the Spell Effect handler of a given spell will be disabled. This value is used to optimize the behavior of spells designed to last for a specific duration.|
|SF_CGdTargetData|source|The spell source (commonly it's a spell caster) entity data. It stores entity type (figure, building or object), entity index and entity's X-Y coordinates in game world. |
|SF_CGdTargetData|target|The spell target entity data. It stores entity type (figure, building or object), entity index and entity X-Y coordinates in game world.|
|uint16_t|xdata_key|The current usage is.|

## SF_CGdSpell
## SF_SpellEffectInfo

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

