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

#### Function Signature

```c
void initializeModule(SpellforceSpellFramework* framework);
```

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

This function is typically called when the Spellforce Spell Framework is first loaded into memory, such as during initialization or startup of a mod or plugin. It is essential to call this function before using any other functionality provided by the Spellforce Spell Framework.

