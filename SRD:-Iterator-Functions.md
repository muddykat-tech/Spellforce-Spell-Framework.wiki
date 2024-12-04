This page provides an overview of Spellforce Framework functions and types which are used to work with an internal engine class known as Iterator. Iterator provides a set of functions which perform calculations necessary to simulate Area-of-Effect logic of the spells and abilities. 

These functions are taken from the `sf_iterator_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_iterator_functions.h`. The iterator functions can be accessed using `iteratorAPI->` prefix, provided this group was previously initialized. In order to initialize the iterator functions you should,

1. Allocate a pointer to the iterator functions within the global scope of your project. This is done as follows: ```IteratorFunctions *iteratorAPI;```

2. Assign this pointer the address of the iterator functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```iteratorAPI = sfsf->iteratorAPI;```

# Functions

### buildingIteratorInit

This function is used to initialize the iterator which works with the buildings in a given area. 

**Parameters:**   
`iterator`: The pointer to the building iterator which must be initialized.  
`x_start`: The minimum X coordinate determining the area of effect the given iterator will work with.
`y_start`: The minimum Y coordinate determining the area of effect the given iterator will work with. 
`x_end`: The maximum X coordinate determining the area of effect the given iterator will work with. 
`y_end`: The maximum Y coordinate determining the area of effect the given iterator will work with.  


**Function Signature:**

```cpp
void buildingIteratorInit(CGdBuildingIterator *iterator, uint16_t x_start, uint16_t y_start, uint16_t x_end, uint16_t y_end);
```

**Example Usage:**

```cpp
iteratorAPI->buildingIteratorInit(&iterator_memory, 0x0, 0x0, 0x3ff, 0x3ff);
```

---

### buildingIteratorSetPointers

**Parameters:**

`iterator`: The pointer to the building iterator for which pointers will be set.  
`SF_CGdBuilding`: The pointer to the building that the iterator will point to.  
`AutoClass22`: A pointer to an additional class object, specific to the context.  
`CGdWorld`: A pointer to the CGdWorld structure used in processing.  

**Function Signature:**

```cpp
void buildingIteratorSetPointers(CGdBuildingIterator *iterator, void *SF_CGdBuilding, void *AutoClass22, void *CGdWorld);
```

**Example Usage:**

```cpp
buildingIteratorSetPointers(&buildingIterator, &myBuilding, autoClassInstance, &myWorld);
```

---

### disposeFigureIterator

**Parameters:**

`iterator`: The figure iterator that is to be disposed.  

**Function Signature:**

```cpp
void disposeFigureIterator(CGdFigureIterator iterator);
```

**Example Usage:**

```cpp
disposeFigureIterator(iterator);
```

---

### figureIteratorInit

**Parameters:**

`iterator`: The pointer to the figure iterator that will be initialized.  
`x_start`: The starting x-coordinate for the figure iterator.  
`y_start`: The starting y-coordinate for the figure iterator.  
`x_end`: The ending x-coordinate for the figure iterator.  
`y_end`: The ending y-coordinate for the figure iterator.  

**Function Signature:**

```cpp
void figureIteratorInit(CGdFigureIterator *iterator, uint16_t x_start, uint16_t y_start, uint16_t x_end, uint16_t y_end);
```

**Example Usage:**

This function is deprecated. Please, use [setupFigureIterator](#setupFigureIterator) instead.

```cpp
iteratorAPI->figureIteratorInit(&iterator_memory, 0x0, 0x0, 0x3ff, 0x3ff);
```

---

### figureIteratorSetPointers

**Parameters:**

`iterator`: The pointer to the figure iterator for which pointers will be set.  
`figure`: The pointer to the figure that the iterator will point to.  
`AutoClass22`: A pointer to an additional class object, specific to the context.  
`CGdWorld`: A pointer to the CGdWorld structure used in processing.  

**Function Signature:**

```cpp
void figureIteratorSetPointers(CGdFigureIterator *iterator, SF_CGdFigure *figure, void *AutoClass22, void *CGdWorld);
```

**Example Usage:**

```cpp
figureIteratorSetPointers(&iterator, &myFigure, autoClassInstance, &myWorld);
```

---

### getNextBuilding

**Parameters:**

`_this`: The pointer to the building iterator which must be processed.  

**Function Signature:**

```cpp
uint16_t getNextBuilding(CGdBuildingIterator *_this);
```

**Example Usage:**

```cpp
uint16_t buildingIndex = getNextBuilding(&buildingIterator);
```

---

### getNextFigure

**Parameters:**

`iterator`: The pointer to the iterator which must be processed.  

**Function Signature:**

```cpp
uint16_t getNextFigure(CGdFigureIterator *iterator);
```

**Example Usage:**

```cpp
uint16_t figureIndex = getNextFigure(&iterator);
```

---

### iteratorSetArea

**Parameters:**

`iterator`: The pointer to the figure iterator whose area is to be set.  
`position`: The pointer to the SF_Coord structure representing the position.  
`radius`: The radius defining the area of interest for the iterator.  

**Function Signature:**

```cpp
void iteratorSetArea(CGdFigureIterator *iterator, SF_Coord *position, uint16_t radius);
```

**Example Usage:**

```cpp
SF_Coord position = {50, 50};
iteratorSetArea(&iterator, &position, 20);
```

---

### setupFigureIterator

**Parameters:**

`iterator`: The pointer to the figure iterator that is being set up.  
`spell`: The pointer to the SF_CGdSpell that contextualizes the iterator.  

**Function Signature:**

```cpp
void setupFigureIterator(CGdFigureIterator *iterator, SF_CGdSpell *spell);
```

**Example Usage:**

```cpp
setupFigureIterator(&iterator, &mySpell);
```

# Types

### CGdFigureIterator

```cpp
typedef struct __attribute__((packed))
{
	uint32_t ftable_ptr;
	CGdTileIterator_data data;
} CGdFigureIterator;
```


### CGdBuildingIterator;

```cpp
typedef struct __attribute__((packed))
{
	uint32_t btable_ptr;
	CGdTileIterator_data data;
} CGdBuildingIterator;
```