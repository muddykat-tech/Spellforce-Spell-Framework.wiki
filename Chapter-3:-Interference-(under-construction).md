In this chapter we'll learn how to create an Interference spell. The Interference will protect a target from damage directly done with spells during its duration. To simulate this behavior, we will introduce the new type of spell handler - Damage Deal handler. The logic of Interference is supposed to overlap effects of vanilla spells such as Patronize and Shelter. We'll show how to rewrite specific sections of vanilla spells to ensure their mutual compatibility with the Interference.

# Cheatsheet

1. Before you start.

* You should create a new Spell Type for the Interference spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* You should link the new spell to an existing scroll or create the new spell scroll for this.

Deal damage handler.

Alternating interfering vanilla spells.

Implementing refresh handler

Refactoring Shieldwall into a single spell

# Before you start.


* You should create a new Spell Type for the Interference spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* You should link the new spell to an existing scroll or create the new spell scroll for this.

* You should check for vanilla Spell Types interfering with the effect the Interference provides (Patronize and Shelter).
* You should check for those spells Spell Jobs as well (existing Spell Jobs are listed [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/master/src/internal/registry/sf_spelleffect_registry.cpp)). 

You should create new spell matching the reserved Spell Type. It would use two parameters: duration (milliseconds) and resistance (percentage).

![image](https://github.com/user-attachments/assets/a7ff6f74-96c2-4d23-a36d-1724f133014e)


# Code part

## Initialization

The mod initialization remains similar to how we did that in previous chapters. It's recommended to declare macros for vanilla spells which we're going to work with. The Spell Type values should be checked within _GameData.cff_. The Spell Job values can be obtained from internal API files [here (registry/sf_spelleffect_registry.cpp)] (https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/master/src/internal/registry/sf_spelleffect_registry.cpp).

```
#define PATRONIZE_LINE 0x96 // 150
#define SHELTER_LINE 0x9A   // 154
#define PATRONIZE_JOB 0x6b // 107
#define SHELTER_JOB 0x6f   // 111
```

## Spell effect

## Deal Damage handler

Damage handler will be able to get triggered only if you raise the flag CHECK SPELLS BEFORE JOB in Spell Effect handler. It can be done in the following way `_this->SF_CGdFigure->figures[source_index].flags |= F_CHECK_SPELLS_BEFORE_JOB;`

You shouldn't forget turning this flag down when the effect ends (in tick 1 of Spell Effect handler) for the sake of optimization.

```
FigureTryClearCheckSpellsBeforeJob2(_this, spell_index);
FigureClearCheckSpellsBeforeCheckBattle(_this, spell_index, 0);
```

## Implementing refresh handler

## Alternating vanilla spells

### Remaking the Shelter

### Remaking the Patronize



## BONUS: Refactoring the Shieldwall into a single spell

You have noticed that the Patronize spell is an area spell, though it's implemented as a single spell instead of two interrelated spells. This is how most of vanilla AoE spells are made. This way of providing area buffs is less flexible than the implementation we used in the Chapter 2, but it provides virtually the same effect. We suggest to take a look into how the Shieldwall could be alternated to work on the basis of the single Spell Type. 

This subsection is highly optional - feel free to skip it, if you feel that you understood the general idea behind that. However, it's important to mention that the Shieldwall refresh handler adheres to a bit more complicated logic than the Patronize one. The Shieldwall isn't refreshed when it's applied to the same target. It affects new untouched units in area instead of renewing the duration of the spell over and over the same units. Within this subsection we will explain how to transfer those nuances intact.

Before you begin the refactoring, you should create new spell or adapt existing one to have all parameters necessary. It must provide parameters which were stored across different spells before: spell radius, figures amount, bonus modifier percentage, spell duration. The new spell data will look like this:

![image](https://github.com/user-attachments/assets/a147eca3-fd01-42a7-9d92-e97802420b17)

The source code of this implementation can be downloaded [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples/examples/shield_wall/shield_wall_bonus.cpp).
