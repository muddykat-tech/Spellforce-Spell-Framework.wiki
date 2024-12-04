This page provides an overview of Spellforce Framework functions which are used to manipulate figures (units) in a conventional way, meaningly, adhering to the same logic which the gameplay follows.

These functions are taken from the `sf_toolbox_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_toolbox_functions.h`. The toolbox functions can be accessed using `toolboxAPI->` prefix, provided this group was previously initialized. In order to initialize the toolbox functions you should,

1. Allocate a pointer to the toolbox functions within the global scope of your project. This is done as follows: ```ToolboxFunctions *toolboxAPI;```

2. Assign this pointer the address of Toolbox Functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```toolboxAPI = sfsf->toolboxAPI;```

# Functions

### addSpellToFigure

**Parameters:**

`toolbox global object`: The figure toolbox global object used to add a spell to a specific figure.  
`figure_index`: The index of the figure to which the spell is added.  
`spell_index`: The index of the spell being added.  

**Function Signature:**

```cpp
void addSpellToFigure(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index, uint16_t spell_index);
```

**Example Usage:**

```cpp

```

---

### addUnit

**Parameters:**

`toolbox global object`: The figure toolbox global object that provides access to entities within the game.  
`posX`: The X position for the unit's spawn location.  
`posY`: The Y position for the unit's spawn location.  
`owner`: The identifier of the unit's owner.  
`figure_type`: The type of figure being added.  
`spawn_effect`: The effect that occurs upon spawning.  
`npc_id`: The ID of the non-player character.  
`faction`: The faction to which the unit belongs.  
`disable_ai`: A flag indicating whether AI should be disabled for this unit.  

**Function Signature:**

```cpp
uint16_t addUnit(SF_CGdFigureToolbox *_this, uint16_t posX, uint16_t posY, uint16_t owner, uint16_t figure_type, uint16_t spawn_effect, int npc_id, int faction, int disable_ai);
```

**Example Usage:**

```cpp

```

---

### buildingDealDamage

**Parameters:**

`toolbox global object`: The building toolbox global object that provides access to the buildings involved in damage calculations.  
`figure_id`: The ID of the figure that is dealing damage.  
`building_id`: The ID of the structure that is receiving damage.  
`damage`: The amount of damage to be dealt.  
`is_spell_damage`: A flag indicating whether the damage is from a spell.  

**Function Signature:**

```cpp
void buildingDealDamage(void *CGdBuildingToolBox, uint16_t figure_id, uint16_t building_id, uint16_t damage, uint32_t is_spell_damage);
```

**Example Usage:**

```cpp

```

---

### dealDamage

**Parameters:**

`toolbox global object`: The figure toolbox global object that provides access to the figures involved in dealing damage.  
`source_index`: The index of the figure that is dealing damage.  
`target_index`: The index of the figure that is receiving damage.  
`damage`: The amount of damage to be dealt.  
`is_spell_damage`: A flag indicating whether the damage is from a spell.  
`param5`: Additional parameter (purpose should be specified).  
`param6`: Additional parameter (purpose should be specified).  

**Function Signature:**

```cpp
void dealDamage(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index, uint32_t damage, uint32_t is_spell_damage, uint32_t param5, uint32_t param6);
```

**Example Usage:**

```cpp

```

---

### figuresCheckFriendly

**Parameters:**

`toolbox global object`: The figure toolbox global object that provides access to the figures being checked.  
`source_index`: The index of the source figure.  
`target_index`: The index of the target figure.  

**Function Signature:**

```cpp
uint16_t figuresCheckFriendly(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index);
```

**Example Usage:**

```cpp

```

---

### figuresCheckHostile

**Parameters:**

`toolbox global object`: The figure toolbox global object that allows access to the figures being checked.  
`source_index`: The index of the source figure.  
`target_index`: The index of the target figure.  

**Function Signature:**

```cpp
uint16_t figuresCheckHostile(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index);
```

**Example Usage:**

```cpp

```

---

### figuresCheckNeutral

**Parameters:**

`toolbox global object`: The figure toolbox global object that provides access to the figures being checked.  
`source_index`: The index of the source figure.  
`target_index`: The index of the target figure.  

**Function Signature:**

```cpp
uint16_t figuresCheckNeutral(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index);
```

**Example Usage:**

```cpp

```

---

### figureSetNewJob

**Parameters:**

`jobs`: A pointer to the figure jobs that manages job assignments for figures.  
`figure_id`: The ID of the figure for which the job is being set.  
`new_job`: The new job identifier to be assigned to the figure.  
`param_3`: Additional parameter (purpose should be specified).  
`param_4`: Additional parameter (purpose should be specified).  
`param_5`: Additional parameter (purpose should be specified).  

**Function Signature:**

```cpp
void figureSetNewJob(void *CGdFigureJobs, uint32_t figure_id, uint32_t new_job, uint32_t param_3, uint32_t param_4, uint32_t param_5);
```

**Example Usage:**

```cpp

```

---

### findClosestFreePosition

**Parameters:**

`toolbox global object`: The world toolbox global object that provides access to the game world and its coordinates.  
`param_1`: A pointer to the starting coordinate from which to find the closest free position.  
`param_2`: A pointer to the destination coordinate.  
`sector`: The sector of the game world being considered for position finding.  
`return_value`: A pointer where the closest free position will be stored.  

**Function Signature:**

```cpp
bool findClosestFreePosition(SF_CGdWorldToolBox* _this, SF_Coord *param_1, SF_Coord *param_2, uint16_t sector, SF_Coord *return_value);
```

**Example Usage:**

```cpp

```

---

### getFigureFromWorld

**Parameters:**

`toolbox global object`: The world toolbox global object that provides access to the game world.  
`param1`: First query parameter (specific usage should be clarified).  
`param2`: Second query parameter (specific usage should be clarified).  
`param3`: Third query parameter (specific usage should be clarified).  

**Function Signature:**

```cpp
uint16_t getFigureFromWorld(void *CGdWorldToolBox, uint16_t param1, uint16_t param2, uint32_t param3);
```

**Example Usage:**

```cpp

```

---

### getNextNode

**Parameters:**

`linked list`: A pointer to the double linked list from which the next node is retrieved.  
`current_node`: The current node from which the next node is being queried.  

**Function Signature:**

```cpp
uint16_t getNextNode(uint32_t *CGdDoubleLinkedList, uint16_t current_node);
```

**Example Usage:**

```cpp

```

---

### getSpellIndexFromDLL

**Parameters:**

`linked list`: A pointer to the double linked list containing spell indices.  
`spell_job_start_node`: The starting node for the spell job in the linked list.  

**Function Signature:**

```cpp
uint16_t getSpellIndexFromDLL(uint32_t *CGdDoubleLinkedList, uint16_t spell_job_start_node);
```

**Example Usage:**

```cpp

```

---

### getSpellIndexOfType

**Parameters:**

`toolbox global object`: The figure toolbox global object that provides access to the spells associated with figures.  
`target_index`: The index of the target figure.  
`spell_line`: The spell line for which the index is being queried.  
`last_known_index`: The last known spell index.  

**Function Signature:**

```cpp
uint16_t getSpellIndexOfType(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t target_index, uint16_t spell_line, uint16_t last_known_index);
```

**Example Usage:**

```cpp

```

---

### hasSpellOnIt

**Parameters:**

`toolbox global object`: The figure toolbox global object that allows access to the figure being queried.  
`figure_index`: The index of the figure being checked for spells.  
`spell_line_id`: The ID of the spell line being queried.  

**Function Signature:**

```cpp
uint32_t hasSpellOnIt(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index, uint16_t spell_line_id);
```

**Example Usage:**

```cpp

```

---
### isTargetable

**Parameters:**

`toolbox global object`: The figure toolbox global object which provides access to the figure we are checking for targetability.
`figure_index`: The index of the figure which we are checking for being targetable.

**Function Signature:**

```cpp
bool isTargetable(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index);
```

**Example Usage:**

```cpp

```

---

### removeSpellFromList

**Parameters:**

`toolbox global object`: The figure toolbox global object that provides access to the spell list associated with figures.  
`param_1`: The first parameter related to the spell being removed (specific usage should be clarified).  
`param_2`: The second parameter related to the spell being removed (specific usage should be clarified).  

**Function Signature:**

```cpp
uint32_t removeSpellFromList(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t param_1, uint16_t param_2);
```

**Example Usage:**

```cpp

```

---

### rescaleLevelStats

**Parameters:**

`toolbox global object`: The figure toolbox global object used to access the figure whose level statistics are being rescaled.  
`figure_index`: The index of the figure whose statistics are to be adjusted.  

**Function Signature:**

```cpp
void rescaleLevelStats(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index);
```

**Example Usage:**

```cpp

```
