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

The mod initialization remains similar to itself in the previous chapters. For this chapter we recommended declaring macros for vanilla spells which we're going to work with. The Spell Type values should be checked within _GameData.cff_. The Spell Job values can be obtained from internal API files [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/master/src/internal/registry/sf_spelleffect_registry.cpp) (internal/registry/sf_spelleffect_registry.cpp).

```
#define PATRONIZE_LINE 0x96 // 150
#define SHELTER_LINE 0x9A   // 154
#define PATRONIZE_JOB 0x6b // 107
#define SHELTER_JOB 0x6f   // 111
```
You should register the Spell Type, Spell Effect, Spell Refresh and Spell End handlers. Notice, that we will use the same Refresh handler for custom spell and for vanilla spells interfering with it.

Also, we will use new type of handler: Deal Damage handler. Unlike other handlers, it's not called on spell cast. It will be triggered whenever the creature(s) which is affected with the custom spell is damaged. It gets the damage and allows us to modify it. Then we should return the modified damage, and the game engine will handle the new value as usual. The Deal Damage handler is declared in the following way:

```registrationAPI->linkDealDamageHandler(interference_spell, &interference_deal_damage_handler, SpellDamagePhase::PRE);```

There is a new argument SpellDamagePhase. This argument is a flag which determines at what moment the Deal Damage Handler will snap up the damage to a creature. The framework provides three possible phases. `PRE` stands for the initial damage before it was modified in any way. `default` stands for the damage after it was changed by other spells. `post` stands for the final damage value after it was changed by other spells, creature innate resistances and creature's armor.


The Interference provides the similar effect as the Patronize and the Shelter spells from vanilla game. We have to prevent custom and vanilla effects from stacking. The Patronize and the Shelter blind towards the Interference effect by default. We can alternate them by replacing some of their handlers like the Spell Refresh handler. It's worth of noting that ideally it would be possible to alternate the spells by simply replacing their Refresh handlers. However, due to the bug in original code we can't do it that simple. We have to modify their Spell Effect handlers as well to make the custom Refresh handlers working.

The Spellforce framework will trigger the replacements instead of original handlers whenever the triggering events occur. You don't have to replace other handlers like the Spell Type handler. They will continue to work as usual, we shouldn't touch them.


```
    SFSpell *patronize_spell = registrationAPI->registerSpell(PATRONIZE_LINE);
    registrationAPI->linkEffectHandler(patronize_spell, PATRONIZE_JOB, &patronize_effect_handler);
    registrationAPI->linkRefreshHandler(patronize_spell, &interference_patronize_shelter_refresh_handler);

    SFSpell *shelter_spell = registrationAPI->registerSpell(SHELTER_LINE);
    registrationAPI->linkEffectHandler(shelter_spell, SHELTER_JOB, &shelter_effect_handler);
    registrationAPI->linkRefreshHandler(shelter_spell, &interference_patronize_shelter_refresh_handler);
```

You also should declare the Spell Type handler for the Interference. There is nothing new in it: linking the spell with Spell Job, and initializing the starting tick.

```
void __thiscall interference_type_handler(SF_CGdSpell *_this, uint16_t spell_index)
{
    _this->active_spell_list[spell_index].spell_job = INTERFERENCE_JOB;
    spellAPI->setXData(_this, spell_index, SPELL_TICK_COUNT_AUX, 0);
}
```

## Spell effect

We are used that the spell logic is implemented within the Spell Effect handler. However, it's going to be other way for the Interference. We will implement only spell duration timer within the Spell Effect handler (usual current_tick 0 -> current_tick 1 switcher).

The tick 0 will:
* Refresh the spell (remove the previous instance of interference, effectively renewing the spell duration; remove the vanilla spells Patronize and Shelter).
* Add visual effect on activation
* Raise the flag `F_CHECK_SPELLS_BEFORE_JOB` to activate the Deal Damage handler for the figure affected with the spell.
* Disable the spell effect from being triggered until specified amount of time passes.

The tick 1 will:
* Clear flags over a figure affected with the spell for the sake of optimization.
* Finish the spell and remove it from the list of the active spells.


The tick counter can be initialized in a way like this:
```
    uint32_t current_tick = spellAPI->getXData(_this, spell_index, SPELL_TICK_COUNT_AUX);
    spellAPI->addToXData(_this, spell_index, SPELL_TICK_COUNT_AUX, 1);
```

Within the tick 0 let's initiate the refresh. You remember that it's called with the function `checkCanApply()` which might return 1 or 0. For the Interference it will always return 1, because either the spell hasn't existed yet or would get removed as part of the Refresh handler.

```
    if (current_tick == 0)
    // spell start
    {
        if (spellAPI->checkCanApply(_this, spell_index))
        {
```

We should add the flag to the figure which would make it possible to trigger the Deal Damage handler when the figure is damaged.

```
_this->SF_CGdFigure->figures[source_index].flags |= F_CHECK_SPELLS_BEFORE_JOB;
```

Let's also add visuals to the spell.

```
            SF_CGdTargetData relative_data;
            relative_data.position = {0, 0};
            relative_data.entity_type = 1;
            relative_data.entity_index = source_index;
            uint32_t unused;

            SF_Rectangle aux_data;
            aux_data.partA = 0;
            aux_data.partB = 0;

            spellAPI->addVisualEffect(_this, spell_index, kGdEffectSpellHitTarget, &unused, &relative_data, _this->OpaqueClass->current_step, 0x5, &aux_data);
```

Everything necessary is done. We should pull the spell duration from spell data struct.  After we did this, let's disable the spell for a certain amount of in-game ticks to prevent it from triggering until the spell duration passes. 

```
uint16_t ticks_interval = spell_data.params[0];
_this->active_spell_list[spell_index].to_do_count = (uint16_t)((ticks_interval * 10) / 1000);
```

The tick 1 will be even shorter than this:

```
    else
    {
        spellAPI->figTryClrCHkSPlBfrJob2(_this, spell_index);
        spellAPI->figClrChkSplBfrChkBattle(_this, spell_index, 0);
        spellAPI->setEffectDone(_this, spell_index, 0);
    }
```

We clear flags from the figure. It will become invisible for specific type of checks as long as it's not affected with another spell which logic requires on those checks.

And then we end the spell with `setEffectDone()`.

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
