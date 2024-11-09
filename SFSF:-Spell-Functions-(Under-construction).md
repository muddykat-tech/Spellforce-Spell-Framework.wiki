This page provides an overview of Spellforce Framework functions and types which you could use to manipulate all existing spells, both standard and custom. 

These functions are mostly stored within the `sf_spell_functions.h` header file. Please, note that you don't need to include this header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

# Types
## SF_GdSpell

This structure is used to store a single specific instance of a spell. It uses the such parameters as

**to_do_count**

**spell_id**

**spell_line**

**spell_job**

**source**

**target**

**xdata_key**

**DLLNode**

**flags**

```
    uint16_t to_do_count;
    uint16_t spell_id;
    uint16_t spell_line; // aka spell type in shovel's editor
    uint16_t spell_job;  // aka spell line in older code
    SF_CGdTargetData source;
    SF_CGdTargetData target;
    uint16_t xdata_key; // IDK (Seems to be used in ref for things, seen usage in getting target data and others)
    uint16_t DLLNode;
    uint8_t flags;
```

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

