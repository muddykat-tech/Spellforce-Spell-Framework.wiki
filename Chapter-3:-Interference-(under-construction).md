Cheatsheet

Before you start.

Deal damage handler.

Alternating interfering vanilla spells.

Implementing refresh handler

Refactoring Shieldwall into single spell type

# Before you start.

# Deal damage handler

Damage handler will be triggered only if you raise the flag CHECK SPELLS BEFORE JOB. It can be done in the following way `_this->SF_CGdFigure->figures[source_index].flags |= F_CHECK_SPELLS_BEFORE_JOB;`

You shouldn't forget turning this flag down for the sake of optimization when the effect ends (in tick 1 of Spell Effect handler).

```
FigureTryClearCheckSpellsBeforeJob2(_this, spell_index);
FigureClearCheckSpellsBeforeCheckBattle(_this, spell_index, 0);
```

# Alternating vanilla spells

# Implementing refresh handler

# Refactoring Shieldwall into single spell type
