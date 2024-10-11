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

The initialization follows virtually the same template as before. You should make the initial declarations (announce global variables for the framework structures, make macros for custom Spell Type and Spell Job) and create three main functions such as `DllMain`, `RegisterMod` and `InitModule`. The spell is going to employ the five handlers at total. Four of them are well-known to us from the previous chapters. The fifth will be On Hit handler.

The On Hit handler is triggered whenever the target affected with a spell employing this handler attacks an enemy or alternatively gets hit by the enemy. The On Hit handler is used as part of vanilla abilities and spells such as Trueshot, Berserk, Critical Hits, Assistance and some others. This handler intercepts the damage before it's dealt and allows us to modify it. Then the handler returns the damage and game engine processes the new value according to usual logic, for example, reduces damage by the armor rating and subtracts the final value from the enemy's health. 

The framework allows to intercept the damage at different phases of calculations. There are five phases in total, and six moments when we can intercept the incoming damage. These phases will be described in details in [the section below.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/Chapter-4:-Iceblade-(under%E2%80%90construction)#bonus-diagram-of-hit-phases)   

The section of `InitModule` function with handlers linking will look like this:

```
    registrationAPI->linkTypeHandler(iceblade_spell, &iceblade_type_handler);
    registrationAPI->linkEffectHandler(iceblade_spell, ICEBLADE_JOB, &iceblade_effect_handler);
    registrationAPI->linkRefreshHandler(iceblade_spell, &iceblade_refresh_handler);
    registrationAPI->linkOnHitHandler(iceblade_spell, &iceblade_onhit_handler, PHASE_4);
    registrationAPI->linkEndHandler(iceblade_spell, &iceblade_end_handler);
```

The On Hit handler is registered with the `linkOnHitHandler` function of registration API. The last argument can take values from _PHASE_0_ to _PHASE_5_. We recommend to use the phase 4 or phase 5 for the Iceblade, because we want to bypass only armor rating with our spell. We don't want to interrupt the other spells which also affect the damage.

The Spell Type handler will remain the same as for previous persistent spells we made. We must link the Spell Type with its Spell Job and initialize the XData key within the spell which controls spell ticks counter.

```
void __thiscall iceblade_type_handler(SF_CGdSpell *_this, uint16_t spell_index)`
{
    _this->active_spell_list[spell_index].spell_job = ICEBLADE_JOB;
    spellAPI->setXData(_this, spell_index, SPELL_TICK_COUNT_AUX, 0);
}
```


## Common logic

### Spell Effect handler

### Spell Refresh handler

### Spell End handler

## On Hit handler

# Bonus: Diagram of Hit Phases

Because various abilities might modify a hit, the hits are resolved in a few steps. The crucial steps which drastically alternate the consequences of the hit (for example, turn the hit into oneshot) are resolved earlier. Numerical bonuses (for example, weapon enchantments) are resolved in the last turn. The On Hit Handler can be set to intercept the incoming damage during almost of any phases.

![image](https://github.com/user-attachments/assets/e3b4df54-b786-4802-89b0-59f2376adedc)


The full source code of this example can be downloaded [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples/examples/iceblade/iceblade.cpp).