This page provides an overview of Spellforce Framework functions which are used to allow the Spellforce Framework to register, monitor and terminate all active spells in the game world, and also modify their behavior by linking them to custom game logic. 

These functions are taken from the `sf_registration_functions.h` header file. Please, note that you don't need to include that header in your project. It is automatically included as part of the `sfsf.h` general interface.

This page is up-to date for version of the Spellforce Framework **1.02-beta.**

---

Below listed all functions you can find in `sf_registration_functions.h`. The registration functions can be accessed using `registrationAPI->` prefix, provided this group was previously initialized. In order to initialize the registration functions you should,

1. Allocate a pointer to registration functions within the global scope of your project. This is done as follows: ```RegistrationFunctions *registrationAPI;```

2. Assign this pointer the address of the registration functions within the main structure of the Spellforce Framework. Usually this is done as part of `InitModule` function after the framework was initialized. 
This is done in the following way: ```registrationAPI = sfsf->registrationAPI;```