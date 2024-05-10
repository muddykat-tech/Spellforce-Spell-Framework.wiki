### Overview

The `sfsf.h` header file defines the interface for the Spellforce Spell Framework (SFSF). This framework provides developers with a set of functions and structures to interact with the Spellforce game engine and create custom spell types and spell logic.

**Key Components:**

1. **initializeModule**: This function initializes the SFSF module and prepares it for use.
2. **registerSpellTypeHandler**: Allows developers to register custom handlers for spell types.
3. **registerEffectHandler**: Enables registration of custom handlers for spell effects.
4. **apiSpellFunctions**: API functions related core spell functionalities, required for initializing spell data and more.
5. **apiToolboxFunctions**: Toolbox functions for dealing damage, setting and checking flags and more.
6. **apiFigureFunctions**: Functions for managing and manipulating game figures statistics and behavior.
7. **logWarning**: Function for logging warning messages.
8. **logError**: Function for logging error messages.

**Purpose:**

The `sfsf.h` class serves as the primary interface for developers to extend and customize the spell functionality within the Spellforce game. By leveraging the functions and structures provided by this class, developers can create new spell types, define custom spell behaviors, and integrate them seamlessly into the game environment.

**Usage:**

Developers can include the `sfsf.h` header file in their projects to gain access to the functionality provided by the Spellforce Spell Framework. By utilizing the exposed functions and structures, developers can implement complex spell logic.

***

### initializeModule Function

The `initializeModule` function initializes the Spellforce Spell Framework module and prepares it for use.

#### Parameters

- `framework`: A pointer to an instance of the `SpellforceSpellFramework` structure, which contains various function pointers and APIs required for interacting with the Spellforce game engine.

#### Example Usage

```c
#include "sfsf.h"

SpellforceSpellFramework *sfsf;
SpellFunctions *spellAPI;
ToolboxFunctions *toolboxAPI;
FigureFunctions *figureAPI;

extern "C" __declspec(dllexport) void InitModule(SpellforceSpellFramework* framework) {
    // Initialize global variables
    sfsf = framework;
    spellAPI = sfsf->apiSpellFunctions;
    toolboxAPI = sfsf->apiToolboxFunctions;
    figureAPI = sfsf->apiFigureFunctions;

    // Example usage: Register custom spell type and effect handlers for existing spell
    // This will OVERWRITE existing entries, so you can fix or modify vanilla spell types and effects
    // 0xe and 0xeb are the Icestrike or Iceburst Spell, the custom spell effect is a unique address however.
    sfsf->registerSpellTypeHandler(0xe, &custom_spelltype_handler);
    sfsf->registerSpellTypeHandler(0xeb, &custom_spelltype_handler);
    sfsf->registerEffectHandler(0xf2, &custom_spelleffect_handler);
}
```

#### Description

The `initializeModule` function initializes the Spellforce Spell Framework module and prepares it for use. It sets up global variables and function pointers required for interacting with the Spellforce game engine. In the provided example usage, the function sets up global variables for accessing the Spellforce Spell Framework APIs (`spellAPI`, `toolboxAPI`, `figureAPI`) and registers custom spell type and effect handlers using the `registerSpellTypeHandler` and `registerEffectHandler` functions.

This function is typically called when the Spellforce Spell Framework is first loaded into memory, such as during initialization or startup of a mod. It is essential to define this function before using any other functionality provided by the Spellforce Spell Framework.

***
### registerSpellTypeHandler Function

The `registerSpellTypeHandler` function is used to register custom handlers for specific spell types within the Spellforce game engine. This function allows developers to define custom logic for handling the of spells.

#### Parameters

- `spell_index`: The ID of the spell type for which the handler is being registered. This parameter corresponds to the spell index within the `active_spell_list` array.
- `handler`: A pointer to the custom handler function that will be invoked when casting spells of the specified type.

#### Example Usage

```c
// Custom handler function for a spell type
void custom_spelltype_handler(SF_CGdSpell * _this, uint16_t spell_index) {
    // Custom logic for handling the casting and execution of spells
    // ...
}

// Register custom handler for spell type with ID 0xf2, an unused id.
sfsf->registerSpellTypeHandler(0xf2, &custom_spelltype_handler);
```

***

### initializeSpellData Function

The `initializeSpellData` function initializes the data for a spell, making it active and ready for use within the Spellforce game engine.

#### Parameters

- `spell`: A pointer to an instance of the `SF_CGdSpell` structure representing the spell to be initialized.
- `spell_index`: The ID of the spell type being cast.
- `key`: The key indicating the type of spell data to initialize. This parameter determines which aspect of the spell is being initialized, for a spelltype to be valid, you MUST have at least initialized the SPELL_TICK_COUNT.

#### Example Usage

```c
// Spell index is the ID for the TYPE of spell being cast
// Spell Job is the ID for the LOGIC (effect) handler that the spell uses when being cast.
void __thiscall custom_spelltype_handler(SF_CGdSpell * _this, uint16_t spell_index) {
    _this->active_spell_list[spell_index].spell_job = 0xf2; 

    // Required for the spell to be initialized as active
    spellAPI->initializeSpellData(_this, spell_index, SPELL_TICK_COUNT);

    sfsf->logInfo("Spell Handled");
}
```

#### Description

The `initializeSpellData` function is used to initialize a spelltype, making it active and ready for use within the Spellforce game engine. This function is typically called within a custom spell type handler to prepare the spell for execution.

In the provided example usage, the function is called within the `custom_spelltype_handler` function to initialize the data for a custom spell type. The `spell_index` parameter specifies the ID of the spell type being cast, while the `key` parameter indicates the type of spell data to initialize.

This function is essential for ensuring that a spell is properly initialized and ready for execution within the game engine. Failure to call this function will result in the spell not functioning correctly or not being recognized within the game environment.
