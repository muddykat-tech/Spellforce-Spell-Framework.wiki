This page provides an overview of Spellforce Framework functions and types which can be used to manipulate behavior and statistics of the game figures (aka units). 

These functions are taken from the `sf_figure_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_figure_functions.h`. The figure functions can be accessed using `figureAPI->` prefix, provided this group was previously initialized. In order to initialize the figure functions you should,

1. Initalize a pointer to the figure functions within the global scope of your project. This is done as follows: ```FigureFunctions *figureAPI;```

2. Assign this pointer the address of the figure functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```figureAPI = sfsf->figureAPI;```