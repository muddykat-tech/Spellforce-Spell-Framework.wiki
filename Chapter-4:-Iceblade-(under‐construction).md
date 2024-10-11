# Cheatsheet

**1. Before you start**
* You should create a new Spell Type for the Iceblade spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* You should link the new spell to an existing scroll or create the new spell scroll for this.

**2. Implementing usual handlers**
* Create Spell Type Handler which links Spell Type to respective Spell Job and initializes _tick count_ as 0
* Create Spell Effect Handler which governs spell duration
* Create Refresh Handler which prevents the spell from being stacked

**3. On Hit Handler**
* Return the damage unchanged if it's equal to 0 or to 0xf777 (oneshot provided with Critical Strikes)
* If damage is done in melee, subtract the specific percentage out of total damage
* Reduce the subtracted damage by a percentage equal to target's resistance to ice 
* Deal modified damage to a target with toolboxAPI function
* Return remaining damage as function's result (also can be used to return damage unchanged, if the triggering action wasn't melee attack)

# Before you start

The Iceblade will be an individual spell lasting for certain time. It converts a specified percentage of damage dealt by each of the caster's melee attacks into Ice damage, which might make attack more dangerous against enemies with high armor rating or with vulnerability to fire.

Before you start working on your code, we recommend that you complete the following steps:

* You should create a new Spell Type for the Iceblade spell in GameData.cff.

* You should create at least one spell using the new Spell Type.

* You should link the new spell to an existing scroll or create the new spell scroll for this.

You should create new spell matching the reserved Spell Type. It's important to set the spell as belonging to Ice magic (assigning values 5, 2, 1 to all three fields in **Requirements 1** line respectively), because the game automatically determines depending on that what damage type the original damage will be converted to.

The Iceblade has got only two parameters, the first for percentage of damage converted into ice (integer spanning from 1 to 100), the second for spell duration (milliseconds).

![image](https://github.com/user-attachments/assets/65c7c9a1-a5ef-4a29-b5e4-486df2ace523)

# Coding part

## Initialization

## Common handlers

### Spell Type

### Spell Effect

### Spell Refresh

### Spell End

## On Hit handler

# Bonus: Diagram of Hit Phases

Because various abilities might modify a hit, the hits are resolved in a few steps. The crucial steps which drastically alternate the consequences of the hit (for example, turn the hit into oneshot) are resolved earlier. Numerical bonuses (for example, weapon enchantments) are resolved in the last turn. The On Hit Handler can be set to intercept the incoming damage during almost of any phases.

![image](https://github.com/user-attachments/assets/e3b4df54-b786-4802-89b0-59f2376adedc)


The full source code of this example can be downloaded [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples/examples/iceblade/iceblade.cpp).