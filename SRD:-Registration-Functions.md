This page provides an overview of Spellforce Framework functions which are used to allow the Spellforce Framework to register, monitor and terminate all active spells in the game world, and also modify their behavior by linking them to custom game logic. 

These functions are taken from the `sf_registration_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_registration_functions.h`. The registration functions can be accessed using `registrationAPI->` prefix, provided this group was previously initialized. In order to initialize the registration functions you should,

1. Initialize a pointer to registration functions within the global scope of your project. This is done as follows: ```RegistrationFunctions *registrationAPI;```

2. Assign this pointer the address of the registration functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```registrationAPI = sfsf->registrationAPI;```

# Functions
## Registration Functions

### applySpellTag

This function is necessary to implement special spell logic such as Aura, Summon, Domination, Chain or On-Hit. It assigns a tag to the spell that modifies its behavior accordingly. This function is not needed for spells with other logic. The full list of possible tags can be seen [here.](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SRD:-Registration-Functions#spelltag)  

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Spell Tag`: The tag alternating a spell's behavior via assigning the spell to a broader group of spells which share the same core logic. 

**Function Signature:**

```cpp
void applySpellTag(SFSpell *spell, SpellTag tag);
```

**Example Usage:**

```cpp
registrationAPI->applySpellTag(arrows_reflection_spell, TARGET_ONHIT_SPELL);
```

---

### linkDealDamageHandler

This functions is used to link a spell to its Deal Damage handler. This handler will be triggered whenever the target affected by this spell's effect will take damage. The `Phase` parameter will determine the exact moment when this handler is triggered: before or after damage is applied.

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Handler`: Pointer to the Deal Damage handler function.  
`Phase`: The damage phase of a spell when the Deal Damage handler must be triggered.

**Function Signature:**

```cpp
void linkDealDamageHandler(SFSpell *spell, damage_handler_ptr handler, SpellDamagePhase phase);
```

**Example Usage:**

```cpp
registrationAPI->linkDealDamageHandler(interference_spell, &interference_deal_damage_handler, SpellDamagePhase::PRE);
```
---

### linkEffectHandler

This function is used to link a spell to the handler which implements its game logic. 

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Spell job index`: The index used to link the spell with its spell logic.  
`Handler`: Pointer to the Spell Effect handler function.

**Function Signature:**

```cpp
void linkEffectHandler(SFSpell *spell, uint16_t spell_effect_id, handler_ptr effectHandler);
```

**Example Usage:**

```cpp
registrationAPI->linkEffectHandler(shield_wall_spell, SHIELD_WALL_JOB, &shield_wall_effect_handler);
```

---

### linkEndHandler

This function is used to link a spell to its Spell End handler. This handler is automatically called by engine when the spell has to be stopped, but wasn't terminated as part of its game logic.

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Handler`: Pointer to the Spell End handler function.

**Function Signature:**

```cpp
void linkEndHandler(SFSpell *spell, handler_ptr endHandler);
```

**Example Usage:**

```cpp
registrationAPI->linkEndHandler(ignite_spell, &ignite_spellend_handler);
```

---

### linkOnHitHandler

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Handler`: Pointer to the On Hit handler function.  
`Phase`: The hit phase when the On Hit handler must be triggered.

**Function Signature:**

```cpp
void linkOnHitHandler(SFSpell *spell, onhit_handler_ptr onhitHandler, OnHitPhase phase);
```

**Example Usage:**

```cpp
registrationAPI->linkOnHitHandler(iceblade_spell, &iceblade_onhit_handler, PHASE_4);
```

---

### linkRefreshHandler

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Handler`: Pointer to the Spell Refresh handler function.

**Function Signature:**

```cpp
void linkRefreshHandler(SFSpell *spell, refresh_handler_ptr handler);
```

**Example Usage:**

```cpp
registrationAPI->linkRefreshHandler(shield_wall_group_spell, &shield_wall_group_refresh_handler);
```

---

### linkSubEffectHandler

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Handler`: Pointer to the Spell Sub-effect handler function.

**Function Signature:**

```cpp
void linkSubEffectHandler(SFSpell *spell, sub_effect_handler_ptr handler);
```

**Example Usage:**

```cpp
registrationAPI->linkSubEffectHandler(static_spell, &static_sub_effect_handler);
```

---

### linkTypeHandler

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Handler`: Pointer to the Spell Type handler function.

**Function Signature:**

```cpp
void linkTypeHandler(SFSpell *spell, handler_ptr typeHandler);
```

**Example Usage:**

```cpp
registrationAPI->linkTypeHandler(ignite_spell, &ignite_spelltype_handler);
```

---

### registerSpell

**Parameters:**

`Spell`: Pointer to the `SFSpell` structure representing the spell.  
`Spell type ID`: The index used to determine type of the spell (e. g. Firebust, Pain, Healing).

**Function Signature:**

```cpp
SFSpell *registerSpell(uint16_t spell_id);
```

**Example Usage:**

```cpp
// using fixed number
SFSpell *ignite_spell = registrationAPI->registerSpell(242);
// using predefined macro
SFSpell *shield_wall_spell = registrationAPI->registerSpell(SHIELD_WALL_LINE);
```

## Handlers declaration

### Deal Damage Handler

The Deal Damage Handler is called whenever a figure gets damaged, provided the attacked figure is currently under the effect of a spell which was linked to the Deal Damage handler during mod initialization.

The function implementing the Deal Damage handler should be declared as follows:

```cpp
uint16_t __thiscall interference_deal_damage_handler(SF_CGdFigureToolbox *_toolbox, uint16_t source, uint16_t target, uint16_t current_damage, uint16_t is_spell_damage, uint32_t is_ranged_damage, uint16_t spell_id)
``` 

---

### Spell Effect Handler

The function implementing the Spell Effect handler should be declared as follows:

```cpp
``` 

---

### Spell End Handler


The function implementing the Spell End handler should be declared as follows:

```cpp
``` 

### On Hit Handler


The function implementing the On Hit handler should be declared as follows:

```cpp
``` 

---

### Spell Refresh Handler


The function implementing the Spell Refresh handler should be declared as follows:

```cpp
``` 

---

### Spell Subeffect Handler

The function implementing the Spell Subeffect handler should be declared as follows:

```cpp
``` 

---

### Spell Type Handler


The function implementing the Spell Effect handler should be declared as follows:

```cpp
``` 

# Enums

### SpellTag

```
	NONE = 0,
	SUMMON_SPELL,
	DOMINATION_SPELL,
	CHAIN_SPELL,
	WHITE_AURA_SPELL, // In Future versions, we may be able to refactor AURA tags to be more dynamic
	BLACK_AURA_SPELL,
	TARGET_ONHIT_SPELL,
	SPELL_TAG_COUNT
```