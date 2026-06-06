# Cheatsheet

**1. Before you start**
* You should create a new Spell Type for the Iceblade spell in _GameData.cff_.
* You should create at least one spell using the new Spell Type.
* You should link the new spell to an existing scroll or create the new spell scroll for this.

**2. Implementing common handlers**
* Create Spell Type Handler which links Spell Type to respective Spell Job and initializes _tick count_ as 0
* Create Spell Effect Handler which governs spell duration
* Create Refresh Handler which prevents the spell from being stacked

**3. On Hit handler**
* Return the damage unchanged if it's equal to 0 or to 0xf777 (oneshot provided with Critical Hits)
* If damage is done in melee, subtract the specific percentage out of total damage
* Reduce the subtracted damage by a percentage equal to target's resistance to ice 
* Deal modified damage to a target with toolboxAPI function
* Return remaining damage as function's result (also can be used to return damage unchanged, if the triggering action wasn't melee attack)

# Before you start

The Iceblade will be an individual spell lasting for certain time. It converts a specified percentage of damage dealt by each of the caster's melee attacks into ice damage, which might make attack more dangerous against enemies with high armor rating or with ice vulnerability.

Before you start working on your code, we recommend that you complete the following steps:

* You should create a new Spell Type for the Iceblade spell in GameData.cff.

* You should create at least one spell using the new Spell Type.

* You should link the new spell to an existing scroll or create the new spell scroll for this.

You should create new spell matching the reserved Spell Type. It's important to set the spell as belonging to Ice magic (assigning values 5, 2, 1 to all three fields in **Requirements 1** line respectively), because the game automatically determines depending on that what damage type the original damage will be converted to.

The Iceblade has got only two parameters, the first for percentage of damage converted into ice (integer spanning from 1 to 100), the second for spell duration (milliseconds).

![image](https://github.com/user-attachments/assets/65c7c9a1-a5ef-4a29-b5e4-486df2ace523)

# Coding part

From the coding perspective, damage will be divided into two types, physical and ice, in the following way. When the spellcaster under the Iceblade spell effect makes a melee attack:

1. We split the damage value into physical and ice damage according to the percentage determined in Spell Data.
2. We obtain the target's ice resistance and reduce the ice damage value accordingly.
3. We apply ice damage to the target directly as part . We flag ice damage as spell damage.
4. We make the On Hit handler return the physical damage and the game engine proceeds with the reduced value as usual (applies armor mitigation and removes the final value from the target's health). 

## Initialization

The initialization follows virtually the same template as before. You should make the initial declarations (announce global variables for the framework structures, make macros for custom Spell Type and Spell Job) and create three main functions such as `DllMain`, `RegisterMod` and `InitModule`. To ease the job, you could use the default spell template from the repository [here.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples/examples/template/spellforce_template.cpp)

It's also necessary to add new framework structure into declarations, because we'd need its functions to determine figure's current action. It's declared together with other structures within global scope as:

```cpp
AiFunctions *aiAPI;
``` 

Also its pointer must be pulled within `InitModule()` function alongside with pointers to other framework structures.

```cpp
aiAPI = sfsf->aiAPI;
```

The spell is going to employ the five handlers at total. Four of them are well-known to us from the previous chapters. The fifth will be On Hit handler.

The On Hit handler is triggered whenever the target affected with a spell employing this handler attacks an enemy or alternatively gets hit by the enemy. The On Hit handler is used as part of vanilla abilities and spells such as Trueshot, Berserk, Critical Hits, Assistance and some others. This handler intercepts the damage before it's dealt and allows us to modify it. Then the handler returns the damage and game engine processes the new value according to usual logic, for example, reduces damage by the armor rating and subtracts the final value from the enemy's health. 

The framework allows to intercept the damage at different phases of calculations. There are five phases in total, and six moments when we can intercept the incoming damage. These phases will be described in details in [the section below.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/Chapter-4:-Iceblade-(under%E2%80%90construction)#bonus-diagram-of-hit-phases)   

The section of `InitModule` function with handlers linking will look like this:

```cpp
    registrationAPI->linkTypeHandler(iceblade_spell, &iceblade_type_handler);
    registrationAPI->linkEffectHandler(iceblade_spell, ICEBLADE_JOB, &iceblade_effect_handler);
    registrationAPI->linkRefreshHandler(iceblade_spell, &iceblade_refresh_handler);
    registrationAPI->linkOnHitHandler(iceblade_spell, &iceblade_onhit_handler, PHASE_4);
    registrationAPI->linkEndHandler(iceblade_spell, &iceblade_end_handler);
```

The On Hit handler is registered with the `linkOnHitHandler` function of registration API. The last argument can take values from _PHASE_0_ to _PHASE_5_. We recommend to use the phase 4 or phase 5 for the Iceblade, because we want to bypass only armor rating with our spell. We don't want to interrupt the other spells which also affect the damage.

The Spell Type handler will remain the same as for previous persistent spells we made. We must link the Spell Type with its Spell Job and initialize the XData key within the spell which controls spell ticks counter.

```cpp
void __thiscall iceblade_type_handler(SF_CGdSpell *_this, uint16_t spell_index)`
{
    _this->active_spell_list[spell_index].spell_job = ICEBLADE_JOB;
    spellAPI->setXData(_this, spell_index, SPELL_TICK_COUNT_AUX, 0);
}
```


## Common logic

### Spell Effect handler

The spell employing the On Hit handler works in the manner similar to the Deal Damage handler. Its main logic is contained within the On Hit handler. Its Spell Effect handler controls only spell duration and sets up the flags which allow the On Hit handler to be called by in-game events. It means that the Iceblade's Spell Effect handler will repeat the such of the Interference spell. Let's remember how it's done.


**General:**

1. We learn the current tick (can be 0 or 1)
2. We increase the ticks passed by 1.

**Tick 0:**

1. We check whether the spell can be applied to the caster with `checkCanApply`. This triggers the Refresh handler, which removes the previous instance of the Iceblade. We make the spell refreshable on purpose, it means that the new instance would always override the old, effectively renewing the Iceblade duration.
2. We raise the flag `F_CHECK_SPELLS_BEFORE_JOB` for the figure (the caster). The On Hit handler won't work without this flag.
3. We raise the flag `F_CHECK_SPELLS_BEFORE_JOB2` for the spell. This isn't obligatory, but it's helpful for the sake of optimization.
4. We add the visual effect to the spellcaster which will last as long as the spell is active (sadly the visual effect will be visible only if we edit lua scripts in proper way, but we still have to provide this part of code).
5. We disable the spell from being triggered for certain amount of in-game ticks with `to_do_count` trick. We load the spell duration specified in milliseconds from _GameData.cff_ and divide it by 100 to make it match the corresponding amount of in-game ticks. 

**Tick 1:**

1. We put down the flag `F_CHECK_SPELLS_BEFORE_JOB`.
2. We put down the flag `F_CHECK_SPELLS_BEFORE_JOB2`.
3. We end the spell.


The general section of the code will be this:

```cpp
void __thiscall iceblade_effect_handler(SF_CGdSpell *_this, uint16_t spell_index)
{
    SF_GdSpell *spell = &_this->active_spell_list[spell_index];
    uint32_t current_tick = spellAPI->getXData(_this, spell_index, SPELL_TICK_COUNT_AUX);
    spellAPI->addToXData(_this, spell_index, SPELL_TICK_COUNT_AUX, 1);

```
The full tick 0 implementation will look like this:
```cpp
    if (current_tick == 0)
    {
        if (spellAPI->checkCanApply(_this, spell_index))
        {
            SF_CGdResourceSpell spell_data;
            spellAPI->getResourceSpellData(_this->SF_CGdResource, &spell_data, spell->spell_id);

            uint16_t source_index = _this->active_spell_list[spell_index].source.entity_index;

            _this->SF_CGdFigure->figures[source_index].flags |= F_CHECK_SPELLS_BEFORE_JOB;
            _this->active_spell_list[spell_index].flags |= CHECK_SPELLS_BEFORE_JOB2;

            SF_CGdTargetData relative_data;
            figureAPI->getPosition(_this->SF_CGdFigure, &relative_data.position, source_index);
            relative_data.entity_type = 4;
            relative_data.entity_index = 0;
            uint32_t unused;

            SF_Rectangle aux_data;
            aux_data.partA = 0;
            aux_data.partB = 0;
            spellAPI->addVisualEffect(_this, spell_index, kGdEffectSpellHitTarget, &unused, &relative_data, _this->OpaqueClass->current_step, 0, &aux_data);

            uint16_t ticks_interval = spell_data.params[1];
            _this->active_spell_list[spell_index].to_do_count = (uint16_t)((ticks_interval * 10) / 1000);
        }
    }
```

The Spell Effect handler will be complete with the tick 1 is finished. The code for tick 1 will look like this:

```cpp
    else
    {
        spellAPI->figTryClrCHkSPlBfrJob2(_this, spell_index);
        spellAPI->figClrChkSplBfrChkBattle(_this, spell_index, 0);
        spellAPI->removeDLLNode(_this, spell_index);
        spellAPI->setEffectDone(_this, spell_index, 0);
    }
}
```

### Spell Refresh handler

It won't be something new to tell that this framework operates under the idea that persistent custom spells shouldn't be allowed to being stacked one over another. The active instance should be replaced with the new one, or should prevent the new one from being applied to the affected target. The former is how we implemented the Interference in previous chapter. The latter is how we made the Shieldwall spell. Both of them are suitable for our purposes, but the former sounds more user-friendly and we'll go with that in this chapter. Good news that won't have to check for any other spells or abilities as we did with the Interference. Since the Iceblade logic is unique among other spells, we'll have to deal only with the Iceblade and only with that.

In advance, feel free to skip this part if you feel you have already grapsed the idea behind this. Below we'll just recapitulate the same algorithm which we used for the Interference in the previous chapter.

The core problem is that the spell is considered as applied to the spellcaster since the moment it was casted. It means that the target becomes considered as being affected the Iceblade by game engine even _before_ the Refresh handler was triggered. We have to distinct between the old instance (if there is any) and between the new instance (we mean the instance which triggered the Refresh handler).

We can easily do this using spell indexes. The Refresh handler gives us the spell index of the spell which triggered the refresh check. We can also run a check to get the index of a spell with the given type (ICEBLADE) which is currently affecting the target. Moreover, we can force this check to omit the specific index. In case it finds the index we told it to skip and not other suitable index, it would return 0 instead.

```cpp
    uint16_t pruned_spell_index = toolboxAPI->getSpellIndexOfType(_this->SF_CGdFigureToolBox, source_index, ICEBLADE_LINE, spell_index);
```

Hence, we should run a check. If we get some other spell index than the index we got with the Refresh handler, we should clear flags from the target and terminate that spell. 

```cpp
    if (pruned_spell_index != 0)
    {
        spellAPI->figTryClrCHkSPlBfrJob2(_this, pruned_spell_index);
        spellAPI->figClrChkSplBfrChkBattle(_this, pruned_spell_index, 0);
        spellAPI->removeDLLNode(_this, pruned_spell_index);
        spellAPI->setEffectDone(_this, pruned_spell_index, 0);
    }
```

Regardless of whether we removed the old instance or not, we should make the Refresh handler return true, because the target is clean.

The full code will be short and it will look like this:

```cpp
int __thiscall iceblade_refresh_handler(SF_CGdSpell *_this, uint16_t spell_index)
{
    SF_GdSpell *spell = &_this->active_spell_list[spell_index];
    uint16_t source_index = spell->source.entity_index;

    uint16_t pruned_spell_index = toolboxAPI->getSpellIndexOfType(_this->SF_CGdFigureToolBox, source_index, ICEBLADE_LINE, spell_index);
    if (pruned_spell_index != 0)
    {
        spellAPI->figTryClrCHkSPlBfrJob2(_this, pruned_spell_index);
        spellAPI->figClrChkSplBfrChkBattle(_this, pruned_spell_index, 0);
        spellAPI->removeDLLNode(_this, pruned_spell_index);
        spellAPI->setEffectDone(_this, pruned_spell_index, 0);
    }
    return 1;
}
```

### Spell End handler

The Spell End handler is even shorter. This is essentially the tick 1, reiterated separately for the cases where Spell Effect handler wasn't finished correctly for some reasons.

```cpp
void __thiscall iceblade_end_handler(SF_CGdSpell *_this, uint16_t spell_index)
{
    spellAPI->figTryClrCHkSPlBfrJob2(_this, spell_index);
    spellAPI->figClrChkSplBfrChkBattle(_this, spell_index, 0);
    spellAPI->removeDLLNode(_this, spell_index);
    spellAPI->setEffectDone(_this, spell_index, 0);
}
```

## On Hit handler

The main spell logic of Iceblade will be implemented with a completely new handler - the On Hit handler. It was shortly characterized in [Initialization paragraph](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/Chapter-4:-Iceblade-(under%E2%80%90construction)#initialization), but let's explain it in more details.

The On Hit handler gets triggered when the figure which is currently under the effect of a spell linked with this handler makes a hit. The handler intercepts damage dealt at certain point of damage calculations allowing us to modify the damage value according to the spell logic. When we did everything we need according to the spell logic, we return the damage value, and the game engine processes the modified value through all unfinished phases. The On Hit handler is somewhat similar to Deal Damage handler, **but it allows to intercept the damage value before it's actually applied to the target's statistics.**

The On Hit handler is declared in the following way:

```cpp
uint16_t __thiscall iceblade_onhit_handler(SF_CGdFigureJobs *_this, uint16_t source_index, uint16_t target_index, uint16_t damage)
```

When this handler gets triggered, it returns us the index of an attacking figure (source_index), the index of a figure getting hit (target_index) and amount of the damage intercepted at the given phase of damage calculations. Knowing these values, we can check whether the attack was melee and initialize the main logic of the spell, if this condition is met.

Before we get to the main logic, it will be wise to cut off any blind alleys which make our spell redundant. In the case of the Iceblade there are two such situations possible. We may ignore the Iceblade if the attack dealt 0 damage, or when the attack was transformed into oneshot with Critical Hits ability.

The Critical Hits employs its own On Hit handler as well, but it has higher priority than the Iceblade's one (at least, assuming you set handler's phase as 2 or 3 or more). The Critical Hits turns an attack into oneshot by increasing its damage to insanely high value `0x7fff`. Hence, we can use this number to detect the Critical Hits effect instead of inventing more complicated checks.

The interruption block will be short:

```cpp
    if (damage == 0 || damage == 0x7fff)
    {
        return damage;
    }
```

We cut down the blind alleys, but here comes another problem. Unlike as with the most of other handlers we worked with, we don't get the Iceblade spell index directly from the handler. It works as such, because the On Hit handler global object `_this` belongs to `SF_CGdFigureJobs` type instead of `SF_CGdSpell`. This is rectifiable, but would require us remembering about some nuances when using familiar functions from other spells we made before.

To get the Iceblade index, we'd have to manually obtain it searching through the list of active spells over the source figure. 

```cpp
uint16_t spell_index = toolboxAPI->getSpellIndexOfType(_this->CGdFigureToolBox, source_index, ICEBLADE_LINE, 0);
```

We learnt the spell index above. Knowing it, we we can load Spell Data from _GameData.cff_ and also obtain some spell identifiers such as Spell ID or Spell Job which we'll need later. 

```cpp
    SF_GdSpell *spell = &_this->CGdSpell->active_spell_list[spell_index];

    SF_SpellEffectInfo effect_info;
    effect_info.spell_id = spell->spell_id;
    effect_info.job_id = spell->spell_job;

    SF_CGdResourceSpell spell_data;
    spellAPI->getResourceSpellData(_this->CGdResource, &spell_data, effect_info.spell_id);
```

Now we have to check whether the attack triggering the handler was melee. To do so, we can use the new type called `action`. This type can store the action which is currently performed by the figure. 

```cpp
    SF_SGtFigureAction action;
    aiAPI->getTargetAction(_this->CGdFigure, &action, source_index);
```

Sadly, the function `isMeleeAttack` hasn't been made yet. We'd have to work with numbers defining action's type manually. The values `10000` and `0x2711 (10001)` correspond to the melee attack.

```cpp
    bool isMeleeAttack = 0;
    if ((action.type == 10000) || (action.type == 0x2711))
    {
        isMeleeAttack = 1;
    }
```

If the attack was melee, it's time to start dividing damage into two types in accordance with the spell description. 

```cpp
    if (isMeleeAttack)
    {
```

Before applying ice half of damage, we should mitigate it with the target's resistance to ice. The function which returns ice resistance is universal function named `getChanceToResistSpell`, we have employed it once in Chapter 1. The tricky moment is this function automatically determines which resistance it should obtain depending on the attacking spell main skill. In order to identify spell, this function accepts structure of `SF_SpellEffectInfo` type. Gladly, we've declared such structure and filled it with Spell ID and Spell Job above.

```cpp
        uint16_t frost_resistance = spellAPI->getChanceToResistSpell(_this->CGdSpell->unkn2, source_index, target_index, effect_info);
```

We learnt the target's resistance. Let's convert the damage. We can do so in a following way: first we multiply the total damage by the specific percentage and store ice damage into local variable, because we'll need to use this value only within the On Hit handler. 

```cpp
        uint16_t ice_damage = uint16_t(damage * spell_data.params[0] / 100);
```

Then we reduce the total damage by the given value. In case the spell percentage is set higher than 100 for some reasons, we should prevent the physical damage going negative after conversion.  

```cpp
        if (damage >= ice_damage)
        {
            damage -= ice_damage;
        }
        else
        {
            damage = 0;
        }
```

Remember, that we deal ice damage directly within the handler. Though it won't be restrained with target's armor, it shouldn't be allowed to bypass anything. Before dealing ice damage, we should mitigate it with the target's resistance. 

```cpp
        ice_damage -= uint16_t((ice_damage * frost_resistance) / 100);
```

`DealDamage` of toolbox group requires us to give it a couple of arguments such as toolbox object, source and target indexes, amount of damage and also requires us to specify whether the damage comes from a spell and from a ranged or from melee attack. What the last parameter is used for is currently unknown.

To indicate that the damage we deal isn't physical, we should flag it as damage coming from the spell.

```cpp
        toolboxAPI->dealDamage(_this->CGdFigureToolBox, source_index, target_index, ice_damage, 1, 0, 0);
    }
```

Ice damage was applied to the target. Let's close this block and return physical damage to the game engine. We don't have to deal it manually, because the game engine will apply it automatically after finishing all subsequent calculations. Alternatively, this line would return the unchanged physical damage in case the attack wasn't melee.

```cpp
    return damage;
}
```

With that line the On Hit handler is finished, and so is the spell. It is ready to be compiled and tested. However, this chapter isn't finished yet. We've prepared two bonus paragraphs for you to detail some unobvious nuances of On Hit handler.

# Bonus: Reflection of arrows

It's been said that the On Hit handler can be triggered when the spellcaster is hit rather than makes a hit. However, this option isn't enabled by default. Let's explore how this option can be used by example of Arrows reflection spell.

This spell will last for a certain amount of time specified in milliseconds in spell parameters. While it is lasting, the spell will be reflecting any ranged attack which hit the spellcaster back towards the attacker. The caster will remain unharmed, and the enemy will get physical damage (but no damage from enchantments) of their own attack.

To make the spell get triggered on hit, you should tag it during the initialization. This command should be executed after you linked the On Hit handler with the spell. The code will look like this:

```cpp
registrationAPI->applySpellTag(arrows_reflection_spell, TARGET_ONHIT_SPELL);
```

This will reverse the On Hit handler behavior. It won't be triggered anymore when the caster makes attack. It will be triggered only when the caster gets hit.

**NB**: this will also reverse the source/the target behavior. The attacker will be considered the source and the spellcaster will be considered the target.

The handlers like Spell Type, Spell Effect and Spell End for the Arrows Reflection will remain literally the same as the handlers we made for the Iceblade. We won't stop over them here and will proceed directly to the On Hit handler.

The beginning of the On Hit handler will look similar to such of the Iceblade. It's important to cut away blind alleys such as nil damage or oneshot caused by Critical Hits.

```cpp
    if (damage == 0 || damage == 0x7fff)
    {
        return damage;
    }
```

The next check will be made a bit different from how it was made for the Iceblade. The action's type will be resolved in the manner of the blind alley as well. We'll check for the attack type and will immediately interrupt the handler if it doesn't correspond to ranged attack.

The action type for ranged attack is defined with only one number 0x2712 (10002). If we get any other number, we should immediately interrupt the handler and return full damage as its result. 

```cpp
    SF_SGtFigureAction action;
    aiAPI->getTargetAction(_this->CGdFigure, &action, source_index);
    bool isRangedAttack = 0;
    if ((action.type != 0x2712))
    {
        return damage;
    }
```

If action type is equal to 0x2712, we can apply the spell effect to targets (the caster and the attacker).

```cpp
    else
    {
    SF_Rectangle spell_vector;
    spell_vector = get_spell_vector(&_this->CGdFigure->figures[source_index].position, &_this->CGdFigure->figures[target_index].position, &spell_vector);
```

To make the reflected projectile actually fly back towards the attacker, we'd have to calculate manually a vector for it's movement. The function `get_spell_vector` doesn't exist within vanilla functions set. It's going to become part of the framework in later releases, but currently we have to write it ourselves. Let's get to it.

```cpp
SF_Rectangle *get_spell_vector(SF_Coord *source_position, SF_Coord *target_position, SF_Rectangle *spell_vector)
```

The function accepts pointers of the two positions, basically, they are the pointers to structures containing X-Y coordinates of the source and the target. The last argument will pass the pointer to the variable of `SF_Rectangle` type containing the vector we're going to calculate now. 

As you may have noticed, we passed the respective pointers in the On Hit handler accessing figures directly, because we knew their respective indexes. We declared the structure for the vector right before calling the `get_spell_vector` function.

It is important to say that `SF_Rectangle` uses only two points to determine a rectangle, it records its upper-left and lower-right vertices. It means that before calculating the vector, we'd have to find out those vertices among coordinates we've got. To do this, first we have to find the minimum and the maximum X and Y we have.

```cpp
                uint16_t maxY = (source_position->Y <= target_position->Y)
                                    ? (target_position->Y)
                                    : (source_position->Y);

                uint16_t maxX = (source_position->X <= target_position->X)
                                    ? (target_position->X)
                                    : (source_position->X);

                uint16_t minY = (source_position->Y > target_position->Y)
                                    ? (target_position->Y)
                                    : (source_position->Y);

                uint16_t minX = (source_position->X > target_position->X)
                                    ? (target_position->X)
                                    : (source_position->X);
```

When we got maximums and minimums, we should assign them to the rectangle's vertices accordingly. The upper-left vertex should get the smallest numbers, the lower-right vertex should get the highest numbers.

```cpp
    SF_Coord p1;
    SF_Coord p2;
    p1.X = maxX;
    if (minX < maxX)
    {
        p1.X = minX;
    }
    p1.Y = maxY;
    if (minY < maxY)
    {
        p1.Y = minY;
    }

    p2.X = maxX;
    if (maxX <= minX)
    {
        p2.X = minX;
    }
    p2.Y = maxY;
    if (maxY <= minY)
    {
        p2.Y = minY;
    }
```

Let's make the vector now. This involves some complicated calculations to merge X-Y coordinates within a single integer.

```cpp
    spell_vector->partA = p1.Y << 0x10 | p1.X;
    spell_vector->partB = p2.Y << 0x10 | p2.X;
    return spell_vector;
```

Before we launch the projectile, we'll also need to learn the distance between the target and the source. This function exists within game-engine, but we can't call it directly. Let's use it's reverse-engineered variant for now.

```cpp
uint32_t getDistance(SF_Coord *pointA, SF_Coord *pointB)
{

    uint32_t delta;
    uint32_t uVar1;
    uint32_t uVar2;
    uint32_t uVar3;
    uint32_t uVar4;

    delta = (uint32_t)(uint16_t)pointA->X - (uint32_t)(uint16_t)pointB->X;
    uVar2 = (int)delta >> 0x1f;
    uVar2 = (delta ^ uVar2) - uVar2;
    uVar4 = uVar2 & 0xffff;
    delta = (uint32_t)(uint16_t)pointA->Y - (uint32_t)(uint16_t)pointB->Y;
    uVar3 = (int)delta >> 0x1f;
    uVar3 = (delta ^ uVar3) - uVar3;
    uVar1 = uVar3 & 0xffff;
    delta = uVar1;
    if ((uint16_t)uVar2 < (uint16_t)uVar3)
    {
        delta = uVar4;
        uVar4 = uVar1;
    }
    return ((delta * 0xd) >> 5) + uVar4;
}
```

We pass XY coordinates of two points, and the function returns the distance transformed into in-game units (which are numbers of much lesser magnitudes than points' coordinates).  

We should return to the On Hit handler.

```cpp
        uint32_t distance = getDistance(&_this->CGdFigure->figures[source_index].position, &_this->CGdFigure->figures[target_index].position);
```
We got the distance, but we won't need the distance for itself. We should transform it into flight time of our projectile.

```cpp
        distance = ((distance & 0xffff) * 0x578) / 3000;
```

We got the vector and we got flight time of the projectile. It's time to launch the projectile from the target back to source. We can do so with creating a new effect, both visual and actual. We will spawn it with `effectAPI->addEffect` command. It will behave as a projectile due to having key `kGdEffectProjectile`.

We have to create relative data for both the spellcaster and the attacker. The relative data uses the same structure which we used when we were adding visual effects before. It includes entity type (1), figure index and offset from the center (0,0).

Because the new projectile is supposed to be launched from the spellcaster's position, we'll have to use a trick and declare the spellcaster as the source and the attacker as the target.

The effect shouldn't be launched immediately as it's spawned, otherwise it will go effectively invisible. Its tick_start should be made more than just `_this->OpaqueClass->current_step`. For example, you could add the distance value to this number. Tick_count could also be made equal to distance if it's above 0, or just to 1. You should pass the vector variable as the last argument.

The code will look like this:

```cpp
        SF_CGdTargetData source = {1, target_index, {0, 0}};
        SF_CGdTargetData target = {1, source_index, {0, 0}};
        uint16_t effect_id = effectAPI->addEffect(_this->CGdEffect, kGdEffectProjectile, &source, &target,
                                                  _this->OpaqueClass->current_step+distance, ((distance != 0) ? distance : 1), &spell_vector);
```

We've dealt with collisions and visuals, but now we have to implement effect logic. This can be done with editing effect XData keys. The necessary XData keys will be source (spellcaster) entity type, target (attacker) entity type, source and target entity indexes, no subspell, physical damage value. 

The code to set these keys will be this:
```cpp
        effectAPI->setEffectXData(_this->CGdEffect, effect_id, EFFECT_ENTITY_TYPE, 1);
        effectAPI->setEffectXData(_this->CGdEffect, effect_id, EFFECT_ENTITY_TYPE2, 1);
        effectAPI->setEffectXData(_this->CGdEffect, effect_id, EFFECT_ENTITY_INDEX, source_index);
        effectAPI->setEffectXData(_this->CGdEffect, effect_id, EFFECT_ENTITY_INDEX2, target.entity_index);
        effectAPI->setEffectXData(_this->CGdEffect, effect_id, EFFECT_ADD_SUBSPELL, 1);
        effectAPI->setEffectXData(_this->CGdEffect, effect_id, EFFECT_PHYSICAL_DAMAGE, damage);
```

The projectile is launched and most likely will hit the attacker. The handler is almost completed, however, we should negate damage which spellcaster is going to suffer later.

```cpp
        damage = 0;
        return damage;
    }
}
```

The On Hit handler is done. The spell showing defensive usage of the On Hit handler is complete and ready to be tested.

# Bonus: Diagram of Hit Phases

Because various abilities might modify a hit and we want them to not contradict each other, the hits are resolved in a few steps. The crucial steps which drastically alternate the consequences of the hit (for example, turn the hit into oneshot) are resolved earlier. Numerical bonuses (for example, weapon enchantments) are resolved in the last turn. 

The On Hit handler can be set to intercept the incoming damage during almost any of phases. The phases are numbered from 0 to 5. The rule of thumb is that the On Hit handler gets triggered in between the previous phase and the phase it is assigned to. For example, the On Hit handler assigned to `PHASE_4` would be triggered before weapon enchantments are added into damage calculations.

The custom spells occupying the same phase with vanilla spells are always triggered before vanilla spells. If two spells of the same group (e. g. two custom spells or two vanilla spells) take place during the same phase, they take turns according to their IDs with smaller numbers coming before greater.

The phases are named _priorities_ in the diagram below. The diagram reflects the phases order, however, it lacks some nuances. We will explain them now.

Before phase 0 the equipment sets effects work. For example, the _Critical hand-to-hand hits_ set triples original damage before it gets modified with the _Durability_ or split between allied units with the _Assistance_.

The On Hit handler which is assigned `PHASE_0` would work after equipment set effect is done.

* **Phase 0** stands for spells which might increase or decrease damage amount such as Berserk, Durability and others. You might notice that though the Iceblade alternates damage, we didn't put it in in this phase. We did so, because the Iceblade doesn't change the damage amount. It only divides it into two types.

* **Phase 1** checks whether the attack should be turned into oneshot by any of abilities providing such effect (e. g. _Critical Hits_).

* **Phase 2** stands for the _Assistance_ check. However if the attack was previously turned into oneshot, the _Assistance_ would do nothing. The custom spell inserted in phase 2 would always get triggered before the _Assistance_.

* **Phase 3** stands for the _Riposte_ ability check. The _Riposte_ can be applied only if the attack is melee. The custom spell is applied before the check for melee takes place.

* **Phase 4** stands for applying the weapon enchantments.

* **Phase 5** is empty. You could place the custom On Hit handler here if you wish it to happen after vanilla logic is completed.

* All units special abilities are applied after all phases are finished, namely after phase 5.

![image](https://github.com/user-attachments/assets/e3b4df54-b786-4802-89b0-59f2376adedc)


The full source code of this example can be downloaded [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples-for-new-version/examples/iceblade/iceblade.cpp) and [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/examples-for-new-version/examples/arrow_reflection/arrow_reflection.cpp).