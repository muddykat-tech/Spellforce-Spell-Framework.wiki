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

`CGdFigureToolbox`: The figure toolbox global object that provides access to the figure being modified.  
`figure_index`: The index of the figure to which the spell is being added.  
`spell_index`: The index of the spell being added to the figure.

**Function Signature:**

```cpp
void addSpellToFigure(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index, uint16_t spell_index);
```

**Example Usage:**

```cpp

```

---

### buildingDealDamage

**Parameters:**

`CGdBuildingToolBox`: The building toolbox global object providing access to building data.  
`building_id`: The ID of the building that is taking damage.  
`damage`: The amount of damage to be dealt.  
`figure_id`: The ID of the figure causing the damage.  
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

`CGdFigureToolbox`: The figure toolbox global object that contains the figures involved in the damage calculation.  
`damage`: The amount of damage to be dealt.  
`is_spell_damage`: A flag indicating whether the damage is from a spell.  
`param5`: Additional parameter for further processing.  
`param6`: Additional parameter for further processing.  
`source_index`: The index of the figure causing the damage.  
`target_index`: The index of the figure receiving the damage.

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

`CGdFigureToolbox`: The figure toolbox global object which provides access to the figures being checked.  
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

`CGdFigureToolbox`: The figure toolbox global object that provides access to the figures being checked.  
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

`CGdFigureToolbox`: The figure toolbox global object which provides access to the figures being checked.  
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

### findClosestFreePosition

**Parameters:**

`_this`: The global world toolbox object which provides access to the world data.  
`param_1`: A pointer to the coordinate structure used for processing positions.  
`param_2`: A pointer to the coordinate structure that will store the closest free position found.  
`sector`: The sector within which to search for a free position.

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

`CGdWorldToolBox`: The world toolbox global object which provides access to world data.  
`param1`: The first parameter used for retrieving the figure.  
`param2`: The second parameter used for retrieving the figure.  
`param3`: Additional parameter that may influence the retrieval process.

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

`CGdDoubleLinkedList`: A pointer to the double linked list from which to retrieve the next node.  
`current_node`: The current node from which the next node is to be retrieved.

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

`CGdDoubleLinkedList`: A pointer to the double linked list containing spell data.  
`spell_job_start_node`: The starting node of the spell job from which to retrieve the spell index.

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

`CGdFigureToolbox`: The figure toolbox global object that provides access to the figures being checked for spells.  
`last_known_index`: The last known index of the spell.  
`spell_line`: The line number of the spell to retrieve.  
`target_index`: The index of the target figure.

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

`CGdFigureToolbox`: The figure toolbox global object which provides access to the figure being checked.  
`figure_index`: The index of the figure that is being examined for the spell.  
`spell_line_id`: The ID of the spell line to check against.

**Function Signature:**

```cpp
uint32_t hasSpellOnIt(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index, uint16_t spell_line_id);
```

**Example Usage:**

```cpp

```

---

### removeSpellFromList

**Parameters:**

`CGdFigureToolbox`: The figure toolbox global object which provides access to the figures being modified.  
`param_1`: The first parameter used for the removal process.  
`param_2`: The second parameter used for the removal process.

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

`CGdFigureToolbox`: The figure toolbox global object that provides access to the figure being modified.  
`figure_index`: The index of the figure whose level statistics are to be rescaled.

**Function Signature:**

```cpp
void rescaleLevelStats(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index);
```

**Example Usage:**

```cpp

```

---

### figureSetNewJob

**Parameters:**

`CGdFigureJobs`: A pointer to the figure jobs object that manages the job assignments of figures.  
`figure_id`: The ID of the figure to set a new job for.  
`new_job`: The ID of the new job to assign.  
`param_3`: Additional parameter for further processing.  
`param_4`: Additional parameter for further processing.  
`param_5`: Additional parameter for further processing.

**Function Signature:**

```cpp
void figureSetNewJob(void *CGdFigureJobs, uint32_t figure_id, uint32_t new_job, uint32_t param_3, uint32_t param_4, uint32_t param_5);
```

**Example Usage:**

```cpp

```

---

### addUnit

**Parameters:**

`_this`: The figure toolbox global object which provides access to the figures being added.  
`figure_type`: The type of the figure being added.  
`owner`: The index of the owner of the figure.  
`npc_id`: The ID of the NPC being added.  
`posX`: The X position where the figure will be spawned.  
`posY`: The Y position where the figure will be spawned.  
`spawn_effect`: The effect to apply upon spawning.  
`faction`: The faction of the figure being added.

**Function Signature:**

```cpp
uint16_t addUnit(SF_CGdFigureToolbox *_this, uint16_t posX, uint16_t posY, uint16_t owner, uint16_t figure_type, uint16_t spawn_effect, int npc_id, int faction, int disable_ai);
```

**Example Usage:**

```cpp

```
