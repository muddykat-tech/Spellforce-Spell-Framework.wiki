In this chapter we'll learn how to create an Interference spell. In this chapter we'll introduce the new type of handler - Damage Deal handler. Also, we will introduce how to work with vanilla spells to prevent them from conflict with the custom spell. The Interference will protect a target from damage directly done with spells during its duration. The logic of Interference is supposed to overlap effects of vanilla spells such as Patronize and Shelter. We'll show how to rewrite specific sections of mentioned spells to make their behavior compatible with Interference.

# Cheatsheet

Before you start.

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
* You should check for those spells Spell Jobs as well (existing Spell Jobs are stored [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/master/src/internal/registry/sf_spelleffect_registry.cpp)). 

You should create new spell matching the reserved Spell Type. It would use two parameters: duration (milliseconds) and resistance (percentage).

![image](https://github.com/user-attachments/assets/a7ff6f74-96c2-4d23-a36d-1724f133014e)


# Code part

## Spell Effect handler

## Deal Damage handler

Damage handler will be able to get triggered only if you raise the flag CHECK SPELLS BEFORE JOB in Spell Effect handler. It can be done in the following way `_this->SF_CGdFigure->figures[source_index].flags |= F_CHECK_SPELLS_BEFORE_JOB;`

You shouldn't forget turning this flag down when the effect ends (in tick 1 of Spell Effect handler) for the sake of optimization.

```
FigureTryClearCheckSpellsBeforeJob2(_this, spell_index);
FigureClearCheckSpellsBeforeCheckBattle(_this, spell_index, 0);
```

## Implementing refresh handler

## Alternating vanilla spells



## Refactoring Shieldwall into a single spell