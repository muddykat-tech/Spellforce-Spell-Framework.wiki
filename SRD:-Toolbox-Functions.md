This page provides an overview of Spellforce Framework functions which are used to manipulate figures (units) in a conventional way, meaningly, adhering to the same logic which the gameplay follows.

These functions are taken from the `sf_toolbox_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_toolbox_functions.h`. The toolbox functions can be accessed using `toolboxAPI->` prefix, provided this group was previously initialized. In order to initialize the toolbox functions you should,

1. Allocate a pointer to the toolbox functions within the global scope of your project. This is done as follows: ```ToolboxFunctions *toolboxAPI;```

2. Assign this pointer the address of Toolbox Functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```toolboxAPI = sfsf->toolboxAPI;```