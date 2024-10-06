# Cheatsheet

**1. Before you start**
* You should create a new Spell Type for the Iceblade spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* You should link the new spell to an existing scroll or create the new spell scroll for this.

**2. Implementing usual handlers**
* Create Spell Type Handler which links Spell Type to respective Spell Job and initializes TICK COUNT as 0
* Create Spell Effect Handler which governs spell duration
* Create Refresh Handler which prevents the spell from being stacked

**3. On hit handler**
* Return the damage unchanged if it's equal to 0 or to 0xf777 (instant kill by Critical Strikes)
* If damage is done in melee, subtract the specific percentage out of total damage
* Modify this percentage with target's resistance to Ice 
* Deal modified damage to a target with toolboxAPI
* Return remaining damage as function's result (also can be used to return damage unchanged, if attack was ranged)

# Before you start

# Coding part

The full source code of this example can be downloaded [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples/examples/iceblade/iceblade.cpp).