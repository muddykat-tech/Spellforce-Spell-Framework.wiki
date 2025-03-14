This page provides an overview of Spellforce Framework functions which are used to manipulate figures (units) in a conventional way, meaningly, adhering to the same logic which the gameplay follows.

These functions are taken from the `sf_toolbox_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_toolbox_functions.h`. The toolbox functions can be accessed using `toolboxAPI->` prefix, provided this group was previously initialized. In order to initialize the toolbox functions you should,

1. Declare a pointer for the toolbox functions within global variables of your project. This is done as follows: ```ToolboxFunctions *toolboxAPI;```

2. Assign this pointer the address of Toolbox Functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```toolboxAPI = sfsf->toolboxAPI;```

# Functions

### addSpellToFigure

**Description:**

This function extends a spell instance to another figure. It makes the game engine regard both the source and new targets as affected by the same spell instance. The spell will be displayed in the UI of all affected units. Please note, this function does not automatically provide actual spell effect to the newly affected targets. In order to provide spell effect to them, the spell logic must be handled separately for each new target.

**Parameters:**

`CGdFigureToolbox`: The pointer to the toolbox global object.
`figure_index`: The index of the figure to which the spell is added.  
`spell_index`: The index of the spell being added.  

**Function Signature:**

```cpp
void addSpellToFigure(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index, uint16_t spell_index);
```

**Example Usage:**

```cpp
toolboxAPI->addSpellToFigure(_this->SF_CGdFigureToolBox, target_index, spell_index);
```

---

### addUnit

**Description:**

This function is used to spawn a given unit in the game world. The function allows to specify the coordinates of a spawn, the figure's faction, figure's type and other parameters (see below). 

Once the function is completed, it returns the target index of a spawned figure. 

**Parameters:**

`_this`: The pointer to the toolbox global object.  
`posX`: The X position for the unit's spawn location.  
`posY`: The Y position for the unit's spawn location.    
`owner`: The figure ID of the unit's owner (summoner).    
`figure_type`: The type of figure being added.    
`spawn_effect`: The visual effect that occurs upon spawning.    
`npc_id`: The unit ID according to GameData.  
`faction`: The faction to which the unit belongs.    
`disable_ai`: The AI switcher.   

**Function Signature:**

```cpp
uint16_t addUnit(SF_CGdFigureToolbox *_this, uint16_t posX, uint16_t posY, uint16_t owner, uint16_t figure_type, uint16_t spawn_effect, int npc_id, int faction, int disable_ai);
```

**Example Usage:**

```cpp
summon_index = toolboxAPI->addUnit(_this, real_pos.X, real_pos.Y, owner, creature_type, 0x13, 0,  _this->CGdFigure->figures[master_index].faction, 0);
```

---

### buildingDealDamage

**Description:**

This function should be used instead of `dealDamage` when damage is going to be dealt to a building.

**Parameters:**

`CGdBuildingToolbox`: The pointer to the building toolbox global object.   
`figure_id`: The ID of the figure that is dealing damage.  
`building_id`: The ID of the structure that is receiving damage.  
`damage`: The amount of damage to be dealt.  
`is_spell_damage`: A flag indicating whether the damage is coming from a spell.  

**Function Signature:**

```cpp
void buildingDealDamage(void *CGdBuildingToolBox, uint16_t figure_id, uint16_t building_id, uint16_t damage, uint32_t is_spell_damage);
```

**Example Usage:**

```cpp
if (target.entity_type == 2)
{ 
   toolboxAPI->buildingDealDamage(_this->CGdBuildingToolBox, source_index, target.entity_index, damage, 0);
}
```

---

### dealDamage

**Description:**

This function is used in order to deal damage to a figure. 

**Parameters:**

`CGdFigureToolbox`: The pointer to the toolbox global object. 
`source_index`: The index of the figure that is dealing damage.  
`target_index`: The index of the figure that is receiving damage.  
`damage`: The amount of damage to be dealt.  
`is_spell_damage`: A flag indicating whether the damage is from a spell.  
`param5`: Currently unused. Pass it 0 for safety reasons.
`param6`: Currently unused. Pass it 0 for safety reasons.  

**Function Signature:**

```cpp
void dealDamage(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index, uint32_t damage, uint32_t is_spell_damage, uint32_t param5, uint32_t param6);
```

**Example Usage:**

```cpp
toolboxAPI->dealDamage(_this->SF_CGdFigureToolBox, source_index, target_index, spell_data.params[1], 1, 0, 0);
```

---

### figuresCheckFriendly

**Description:**

This function is used check whether the two figures are being friendly towards each other.

**Parameters:**

`CGdFigureToolbox`: The pointer to the toolbox global object.  
`source_index`: The index of the source figure.  
`target_index`: The index of the target figure.  

**Function Signature:**

```cpp
uint16_t figuresCheckFriendly(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index);
```

**Example Usage:**

```cpp
bool isAlly = toolboxAPI->figuresCheckFriendly(_this->CGdFigureToolBox, source_index, target_index);
```

---

### figuresCheckHostile

**Description:**

This function is used check whether the two figures are being friendly towards each other.

**Parameters:**

`CGdFigureToolbox`: The pointer to the toolbox global object.
`source_index`: The index of the source figure.  
`target_index`: The index of the target figure.  

**Function Signature:**

```cpp
uint16_t figuresCheckHostile(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index);
```

**Example Usage:**

```cpp
bool isEnemy = toolboxAPI->figuresCheckHostile(_this->CGdFigureToolBox, source_index, target_index);
```

---

### figuresCheckNeutral

**Description:**

This function is used check whether the two figures are neutral towards each other.

**Parameters:**

`CGdFigureToolbox`: The pointer to the toolbox global object. 
`source_index`: The index of the source figure.  
`target_index`: The index of the target figure.  

**Function Signature:**

```cpp
uint16_t figuresCheckNeutral(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t source_index, uint16_t target_index);
```

**Example Usage:**

```cpp
bool isNeutral = toolboxAPI->figuresCheckNeutral(_this->CGdFigureToolBox, source_index, target_index);
```

---

### figureSetNewJob

**Description:**

This function is used to make a figure play animation corresponding to the certain activity. The full list of Job IDs can be checked [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/wiki/SRD:-Figure-Functions#figurejobs).

**Parameters:**

`CGdFigureJobs`: The pointer to the figure jobs global object.
`figure_id`: The ID of the figure for which the job is being set.  
`new_job`: The ID of the job which must be assigned to the figure.  
`param_3`: Currently unused. Pass it as 0 for safety reasons. 
`param_4`: Currently unused. Pass it as 0 for safety reasons.  
`param_5`: Currently unused. Pass it as 0 for safety reasons.  

**Function Signature:**

```cpp
void figureSetNewJob(void *CGdFigureJobs, uint32_t figure_id, uint32_t new_job, uint32_t param_3, uint32_t param_4, uint32_t param_5);
```

**Example Usage:**

```cpp
toolboxAPI->figureSetNewJob(_this->CGdFigureJobs, target_index, kGdJobWalkToObject, 1, 0, 0);
```

---

### findClosestFreePosition

**Description:**

This function finds the position closest to the sector and writes it to the variable of your choice.

**Parameters:**

`_this`: The pointer to the world toolbox global object.
`param_1`: The pointer to the starting coordinate from which to find the closest free position.  
`param_2`: The pointer to the destination coordinate.  
`sector`: The sector of the game world being considered for position finding.  
`return_value`: The pointer where the closest free position will be stored.  

**Function Signature:**

```cpp
bool findClosestFreePosition(SF_CGdWorldToolBox* _this, SF_Coord *param_1, SF_Coord *param_2, uint16_t sector, SF_Coord *return_value);
```

**Example Usage:**

```cpp
toolboxAPI->findClosestFreePosition(_this->CGdWorldToolBox, &summon_pos, &offset, sector, &real_pos)
```

---

### getFigureFromWorld

**Parameters:**

`CGdFigureToolbox`: The pointer to the world toolbox global object.  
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

`CGdDoubleLinkedList`: The pointer to the double linked list from which the next node is retrieved.  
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

`CGdDoubleLinkedList`: The pointer to the double linked list containing spell indices.  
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

`CGdFigureToolbox`: The pointer to the toolbox global object.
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

### hasAuraActive

**Parameters:**

`_this`: The pointer to the toolbox global object.
`figure_id`: The index of the figure which aura we're checking.

**Function Signature:**

```cpp
bool hasAuraActive (SF_CGdFigureToolbox *_this, uint16_t figure_id);
```

**Example Usage:**

```cpp
bool hasAura = (SF_CGdFigureToolbox *_this, uint16_t figure_id);
```

---

### hasSpellOnIt

**Parameters:**

`CGdFigureToolbox`: The pointer to the toolbox global object.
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

`CGdFigureToolbox`: The pointer to the toolbox global object.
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

`CGdFigureToolbox`: The pointer to the toolbox global object.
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

`CGdFigureToolbox`: The pointer to the toolbox global object.
`figure_index`: The index of the figure whose statistics are to be adjusted.  

**Function Signature:**

```cpp
void rescaleLevelStats(SF_CGdFigureToolbox *CGdFigureToolbox, uint16_t figure_index);
```

**Example Usage:**

```cpp

```
