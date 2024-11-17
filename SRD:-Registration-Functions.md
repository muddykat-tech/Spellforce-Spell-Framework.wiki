This page provides an overview of Spellforce Framework functions which are used to allow the Spellforce Framework to register, monitor and terminate all active spells in the game world, and also modify their behavior by linking them to custom game logic. 

These functions are taken from the `sf_registration_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_registration_functions.h`. The registration functions can be accessed using `registrationAPI->` prefix, provided this group was previously initialized. In order to initialize the registration functions you should,

1. Initialize a pointer to registration functions within the global scope of your project. This is done as follows: ```RegistrationFunctions *registrationAPI;```

2. Assign this pointer the address of the registration functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```registrationAPI = sfsf->registrationAPI;```

# Functions

### applySpellTag

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`tag`: The spell tag to be applied.

**Function Signature:**

```cpp
void applySpellTag(SFSpell *spell, SpellTag tag);
```

**Example Usage:**

```cpp

```

---

### linkDealDamageHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`handler`: Function pointer type for the damage handler.  
`phase`: The damage phase of the spell.

**Function Signature:**

```cpp
void linkDealDamageHandler(SFSpell *spell, damage_handler_ptr handler, SpellDamagePhase phase);
```

**Example Usage:**

```cpp

```
---

### linkEffectHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`spell_effect_id`: Identifier for the spell's effect.  
`handler`: Function pointer type for the effect handler.

**Function Signature:**

```cpp
void linkEffectHandler(SFSpell *spell, uint16_t spell_effect_id, handler_ptr effectHandler);
```

**Example Usage:**

```cpp

```

---

### linkEndHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`handler`: Function pointer type for the end handler.

**Function Signature:**

```cpp
void linkEndHandler(SFSpell *spell, handler_ptr endHandler);
```

**Example Usage:**

```cpp

```

---

### linkOnHitHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`onhitHandler`: Function pointer type for the on-hit handler.  
`phase`: The hit phase of the spell.

**Function Signature:**

```cpp
void linkOnHitHandler(SFSpell *spell, onhit_handler_ptr onhitHandler, OnHitPhase phase);
```

**Example Usage:**

```cpp

```

---

### linkRefreshHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`handler`: Function pointer type for the refresh handler.

**Function Signature:**

```cpp
void linkRefreshHandler(SFSpell *spell, refresh_handler_ptr handler);
```

**Example Usage:**

```cpp

```

---

### linkSubEffectHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`handler`: Function pointer type for the sub-effect handler.

**Function Signature:**

```cpp
void linkSubEffectHandler(SFSpell *spell, sub_effect_handler_ptr handler);
```

**Example Usage:**

```cpp

```

---

### linkTypeHandler

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`handler`: Function pointer type for the spell handler.

**Function Signature:**

```cpp
void linkTypeHandler(SFSpell *spell, handler_ptr typeHandler);
```

**Example Usage:**

```cpp

```

---


### registerSpell

---

**Parameters:**

`spell`: Pointer to the `SFSpell` structure representing the spell.  
`spell_id`: Unique identifier for the spell.

**Function Signature:**

```cpp
SFSpell *registerSpell(uint16_t spell_id);
```

**Example Usage:**

```cpp

```

# Enums

### SpellTag