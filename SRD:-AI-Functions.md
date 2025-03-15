This page provides an overview of Spellforce Framework functions which are used to control units AI, for example, make units utilize custom spells you have created using the Spellforce Framework.

These functions are taken from the `sf_ai_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **2.0.0-beta.**

---

Below listed all functions you can find in `sf_toolbox_functions.h`. The toolbox functions can be accessed using `aiAPI->` prefix, provided this group was previously initialized. In order to initialize the toolbox functions you should,

1. Declare a pointer for the AI functions within global variables of your project. This is done as follows: ```AiFunctions *aiAPI;```

2. Assign this pointer the address of AI Functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```aiAPI = sfsf->aiAPI;```

# Functions

# Types