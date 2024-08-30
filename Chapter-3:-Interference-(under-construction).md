Cheatsheet

Before you start.

Deal damage handler.

Alternating interfering vanilla spells.

Implementing refresh handler

Refactoring Shieldwall into a single spell

# Before you start.

* You should create a new Spell Type for the Interference spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* You should link the new spell to an existing scroll or create the new spell scroll for this.



# Deal damage handler

Damage handler will be able to get triggered only if you raise the flag CHECK SPELLS BEFORE JOB in Spell Effect handler. It can be done in the following way `_this->SF_CGdFigure->figures[source_index].flags |= F_CHECK_SPELLS_BEFORE_JOB;`

You shouldn't forget turning this flag down when the effect ends (in tick 1 of Spell Effect handler) for the sake of optimization.

```
FigureTryClearCheckSpellsBeforeJob2(_this, spell_index);
FigureClearCheckSpellsBeforeCheckBattle(_this, spell_index, 0);
```

# Alternating vanilla spells

# Implementing refresh handler

# Refactoring Shieldwall into a single spell