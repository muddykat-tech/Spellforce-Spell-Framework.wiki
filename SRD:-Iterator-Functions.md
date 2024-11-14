This page provides an overview of Spellforce Framework functions and types which are used to work with an internal engine class known as Iterator. Iterator provides a set of functions which perform calculations necessary to simulate Area-of-Effect logic of the spells and abilities. 

These functions are taken from the `sf_iterator_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_effect_functions.h`. The iterator functions can be accessed using `iteratorAPI->` prefix, provided this group was previously initialized. In order to initialize the iterator functions you should,

1. Allocate a pointer to the iterator functions within the global scope of your project. This is done as follows: ```IteratorFunctions *iteratorAPI;```

2. Assign this pointer the address of the iterator functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```iteratorAPI = sfsf->iteratorAPI;```