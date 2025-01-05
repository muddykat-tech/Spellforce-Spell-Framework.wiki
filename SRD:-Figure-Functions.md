This page provides an overview of Spellforce Framework functions and types which can be used to manipulate behavior and statistics of the game figures (aka units). 

These functions are taken from the `sf_figure_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_figure_functions.h`. The figure functions can be accessed using `figureAPI->` prefix, provided this group was previously initialized. In order to initialize the figure functions you should,

1. Initalize a pointer to the figure functions within the global scope of your project. This is done as follows: ```FigureFunctions *figureAPI;```

2. Assign this pointer the address of the figure functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```figureAPI = sfsf->figureAPI;```

# Functions

### addAction

This function is used to force a figure to make a specific action. However, this function isn't fully implemented yet, further clarification needed.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`target`: The target index of a figure.  
`maybe_action`: Unclear, probably the action to be added to a figure. [Further reverse-engineering required]    

**Function Signature:**

```cpp
bool addAction(SF_CGdFigure *figure, uint16_t target, void *maybe_action);
```

**Example Usage:**

```cpp

```

---

### addBonusMult

**Parameters:**

`statistic`: The pointer to the figure's statistic (attribute) structure.   
`value`: The percentage to increase the figure's attribute by. The percentage is stored as an integer, and it's limited by [-127;128] span.

**Function Signature:**

```cpp
uint8_t addBonusMult(FigureStatistic *statistic, uint8_t value);
```

**Example Usage:**

```cpp

```

---

### addBonusMultToStatistic

This function can be used to add a percentage bonus to the figure's statistic (attribute) such as Armor, Magic Resistance, Strength, Wisdom, etc. The percentage is represented as an integer number ranging from -127 to 128 (int8_t). The game engine automatically recalculates the figure's statistic whenever the bonus multiplier was added. 

This function is additive, whenever you activate it again, the new value will be added on the top of the already existing bonus.

The same function can be used to decrease figure's statistic by percentage, to do so you should add the negative value instead of positive.

**Parameters:**

`figure`: The pointer to the Figure global object.   
`key`: The statistic data key to which the bonus multiplier will be added.   
`target`: The target index of a figure which statistic must be increased.  
`value`: The percentage to increase the figure's attribute by. The percentage is stored as an integer, and it's limited by [-127;128] span.  

**Function Signature:**

```cpp
void addBonusMultToStatistic(SF_CGdFigure *figure, StatisticDataKey key, uint16_t target, int8_t value);
```

**Example Usage:**

```cpp
figureAPI->addBonusMultToStatistic(_this->SF_CGdFigure, ARMOR, target_index, recalc_value);
```

---

### decreaseHealth

This function can be used to decrease the current health of a figure by certain amount.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of a figure which health will be decreased.   
`amount`: The integer the health will be decreased by.   

**Function Signature:**

```cpp
void decreaseHealth(SF_CGdFigure *figure, uint16_t figure_id, uint16_t amount);
```

**Example Usage:**

```cpp
figureAPI->(_this->SF_CGdFigure, target_index, fire_damage);
```

---

### getAggroValue

This function can be used to check the aggressiveness value the source figure has towards the target.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of a source figure which aggressiveness we want to check.   
`target_index`: The index of a figure towards which we want to check the aggressiveness of the source figure.   

**Function Signature:**

```cpp
uint16_t getAggroValue(SF_CGdFigure *, uint16_t figure_id, uint16_t target_index);
```

**Example Usage:**

```cpp
figureAPI->getAggroValue(_this->SF_CGdFigure, source_index, target_index);
```

---

### getCurrentHealth

This function can be used to obtain a figure's current health.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of a figure health of which we want to obtain.  

**Function Signature:**

```cpp
uint16_t getCurrentHealth(SF_CGdFigure *figure, uint16_t figure_id);
```

**Example Usage:**

```cpp
uint16_t current_health = figureAPI->getCurrentHealth(_this->CGdFigure, target_index);
```

---

### getCurrentMaxHealth

This function is used to obtain figure's maximum health.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of a figure maximum health of which we want to obtain. 

**Function Signature:**

```cpp
uint16_t getCurrentMaxHealth(SF_CGdFigure *figure, uint16_t figure_id);
```

**Example Usage:**

```cpp
uint16_t max_health = figureAPI->getCurrentMaxHealth(_this->CGdFigure, target_index);
```

---

### getCurrentMaxMana

This function can be used to obtain the figure's maximum mana.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of a figure for which we want to obtain the maximum mana.   

**Function Signature:**

```cpp
uint16_t getCurrentMaxMana(SF_CGdFigure *figure, uint16_t figure_id);
```

**Example Usage:**

```cpp
uint16_t max_mana = figureAPI->getCurrentMaxMana(_this->CGdFigure, target_index);
```

---

### getJob

This function can be used to learn the figure's current job.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of a figure which job we want to obtain.   

**Function Signature:**

```cpp
uint16_t getJob(SF_CGdFigure *figure, uint16_t figure_id);
```

**Example Usage:**

```cpp
figureAPI->getJob(_this->CGdFigure, target_index);
```

---

### getManaCurrent

This function can be used to retrieve the current amount of figure's mana.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of the figure for which we want to retrieve the current amount of mana.   

**Function Signature:**

```cpp
uint16_t getManaCurrent(SF_CGdFigure *figure, uint16_t figure_id);
```

**Example Usage:**

```cpp
uint16_t current_mana = figureAPI->getManaCurrent(_this->CGdFigure, target_index);
```

---

### getPosition

This function can be used to obtain an object X-Y coordinates and write them into `SF_Coord` structure.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`position`: Pointer to the structure that saves X-Y coordinates.   
`figure_id`: The index of a figure which coordinates we want to know.   

**Function Signature:**

```cpp
SF_Coord getPosition(SF_CGdFigure *figure, SF_Coord *position, uint16_t figure_id);
```

**Example Usage:**

```cpp
SF_Coord figure_position = figureAPI->getPosition(_this->SF_CGdFigure, &cast_center, source_index);
```

---

### getSpellJobStartNode

This function can be used to obtain the ID of the starting node of the spell job.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_index`: The index of the figure affected with a spell which job's starting node ID we want to obtain.   

**Function Signature:**

```cpp
uint16_t getSpellJobStartNode(SF_CGdFigure *figure, uint16_t figure_index);
```

**Example Usage:**

```cpp
starting_node = figureAPI->getSpellJobStartNode(_this->SF_CGdFigure, target_index) 
```

---

### getTargetAction

This function can be used to learn what activity the figure is currently doing.

**Parameters:**

`figure`: Pointer to the Figure global object.   
`action`: Pointer to the action structure which stores target action.   
`figure_id`: The target index of a figure which action we want to obtain.   

**Function Signature:**

```cpp
SF_SGtFigureAction *getTargetAction(SF_CGdFigure *figure, SF_SGtFigureAction *action, uint16_t figure_id);
```

**Example Usage:**

```cpp
figureAPI->getTargetAction(_this->CGdFigure, &action, source_index);
```

---

### getWeaponStats

**Parameters:**

`figure`: Pointer to the Figure global object.
`stats_in`: Pointer to the structure that contains input stats for the weapon.
`figure_id`: The index of the figure for which we want to retrieve the weapon stats.

**Function Signature:**

```cpp
SF_CGdFigureWeaponStats *getWeaponStats(SF_CGdFigure *figure, SF_CGdFigureWeaponStats *stats_in, uint16_t figure_id);
```

**Example Usage:**

```cpp

```

---


### isAlive

**Parameters:**

`figure`: Pointer to the Figure global object.   
`target`: The target index or identifier for which we want to check if alive.   

**Function Signature:**

```cpp
bool isAlive(SF_CGdFigure *figure, uint16_t target);
```

**Example Usage:**

```cpp

```

---

### isFlagSet

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_index`: The index of the figure for which we need to check the flag.   
`flag`: The flag to check.   

**Function Signature:**

```cpp
bool isFlagSet(SF_CGdFigure *figure, uint16_t figure_index, GdFigureFlags flag);
```

**Example Usage:**

```cpp

```

---

### rescaleHealth

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of the figure whose health to rescale.   
`max_health`: The new maximum health value.   

**Function Signature:**

```cpp
void rescaleHealth(SF_CGdFigure *figure, uint16_t figure_id, uint16_t max_health);
```

**Example Usage:**

```cpp

```

---

### rescaleMana

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of the figure whose mana to rescale.   
`max_mana`: The new maximum mana value.   

**Function Signature:**

```cpp
void rescaleMana(SF_CGdFigure *figure, uint16_t figure_id, uint16_t max_mana);
```

**Example Usage:**

```cpp

```

---

### setAggroValue

**Parameters:**

`figure`: Pointer to the Figure global object.   
`figure_id`: The index of the figure for which we want to set the aggro value.   
`target_index`: The target index related to aggro.   
`aggroValue`: The new aggro value.   
`unkn`: An unknown parameter.   

**Function Signature:**

```cpp
void setAggroValue(SF_CGdFigure *, uint16_t figure_id, uint16_t target_index, uint16_t aggroValue, uint32_t unkn);
```

**Example Usage:**

```cpp

```

---

### setJobToDoCount

**Parameters:**

`figure`: Pointer to the Figure global object.   
`target_index`: The target index of the job.   
`value`: The new count value to set.   

**Function Signature:**

```cpp
void setJobToDoCount(SF_CGdFigure *figure, uint16_t target_index, uint16_t value);
```

**Example Usage:**

```cpp

```

---

### setTask

**Parameters:**

`_figure`: Pointer to the Figure global object.   
`figure_index`: The index of the figure for which to set the task.   
`figureTask`: The task to assign to the figure.   

**Function Signature:**

```cpp
void setTask(SF_CGdFigure *_figure, uint16_t figure_index, CGdFigureTask figureTask);
```

**Example Usage:**

```cpp

```

---

### setWalkSpeed

**Parameters:**

`figure`: Pointer to the Figure global object.   
`target`: The target index or identifier for which we want to set the walk speed.   
`value`: The new speed value to apply.

**Function Signature:**

```cpp
bool setWalkSpeed(SF_CGdFigure *figure, uint16_t target, uint16_t value);
```

**Example Usage:**

```cpp

```

--- 


### subMana

**Parameters:**

`_this`: Pointer to the Figure global object.   
`param_1`: The first parameter related to subtracting mana.   
`param_2`: The second parameter related to the mana operation.   

**Function Signature:**

```cpp
void subMana(SF_CGdFigure *_this, uint16_t param_1, uint32_t param_2);
```

**Example Usage:**

```cpp

```

# Enums

### FigureJobs

### StatisticDataKey

```cpp
    ARMOR,
    AGILITY,
    CHARISMA,
    DEXTERITY,
    HEALTH,
    INTELLIGENCE,
    MANA_STUFF,
    STAMINA,
    STRENGTH,
    WISDOM,
    RESISTANCE_FIRE,
    RESISTANCE_ICE,
    RESISTANCE_MENTAL,
    RESISTANCE_BLACK,
    WALK_SPEED,
    FIGHT_SPEED,
    CAST_SPEED
```