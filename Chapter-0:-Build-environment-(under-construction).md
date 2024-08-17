Table of contents
# Framework
## Installing the Framework 
To install the Spellforce Spell Framework to your game, please follow these steps:

1. Download the framework DLL from [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/releases).

2. Place the `sfsf.asi` in the game original folder.

3. To make the mods using the SFSF work, place the mods files (.sfm) in  /sfsf subfolder within the game original folder. The mods will be automatically recognized and loaded when the game starts.

4. To use the framework for creating your own mods, you should download the release version of API headers from [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/tree/master/src/api). Place them in a folder which you plan to use to work on the mod. 

   It doesn't have to be the same folder with the framework DLL or sfsf/ folder; we recommend keeping the mod file and the mod source code in separate places.


# Creating a mod
The SFSF mod is a dynamic-link library hooked on by the framework when the game loads. To use the framework functions, you should include the API headers into your project. The API headers are specifically designed for C++ language.
## C++ compiler
## Creating Makefile 
## Building the mod
# Spellforce Editor