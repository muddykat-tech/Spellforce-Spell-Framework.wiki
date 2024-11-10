This page provides an overview of Spellforce Framework functions which are used to work with game objects known as Effects. The Effects are similar to the spells. The Effects control their own visual display and collision logic. The Effects can be used to deliver spell subeffect or even deliver entire spell to a target. Also, the Effects can be used to implement projectile spells.

These functions are taken from the `sf_effects_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_effect_functions.h`. The effect functions can be accessed using `effectAPI->` prefix, provided this group was previously initialized. In order to initialize the effect functions you should,

1. Allocate a pointer to effect functions within the global scope of your project. This is done as follows: ```EffectFunctions *effectAPI;```

2. Assign this pointer the address of Effect Functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```effectAPI = sfsf->effectAPI;```

# Functions

### addEffect

**Description:**

**Function Signature:**

```cpp
uint16_t addEffect(SF_CGDEffect *_this, CGdEffectType effect_id, SF_CGdTargetData *source, SF_CGdTargetData *target, uint32_t tick_start, uint16_t tick_count, SF_Rectangle *param_6);
```

**Example Usage:**

```cpp
uint16_t effect_id = effectAPI->addEffect(_this->CGdEffect, kGdEffectProjectile, &source, &target,
                                                  _this->OpaqueClass->current_step+distance, 1, &spell_vector);
```
--- 

### getEffectXData

**Description:**

**Function Signature:**

```cpp
uint32_t getEffectXData(SF_CGDEffect *_this, uint16_t effect_index, SpellDataKey key);
```

**Example Usage:**

```cpp
uint16_t spell_id = effectAPI->getEffectXData(_this, effect_index, EFFECT_SUBSPELL_ID);
```

---

### setEffectXData

**Description:**

**Function Signature:**

```cpp
void setEffectXData(SF_CGDEffect *_this, uint16_t effect_index, SpellDataKey key, uint32_t value);
```

**Example Usage:**

```cpp
effectAPI->setEffectXData(_this->SF_CGdEffect, effect_id, EFFECT_SPELL_INDEX, spell_index);
```