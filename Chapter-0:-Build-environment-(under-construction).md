This chapter is dedicated to setting up the build environment. It provides the list of programs needed for mod development and a basic guide on how to use them. It explains all necessary actions to get to testing new custom spell as soon as possible. You may already be familiar with these steps. Feel free to skip this chapter if you already know the steps listed here.


# Framework
## Installing the Framework 
To install the Spellforce Spell Framework to your game, please follow these steps:

1. Download the framework DLL from [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/releases).

2. Place the `sfsf.asi` in the game original folder.

3. To make the SFSF mods work, place the mods files (.sfm) in  `/sfsf` subfolder within the game original folder. The mods will be automatically recognized and loaded when the game starts.

4. To use the framework for creating your own mods, you should download the release version of API headers from [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/tree/master/src/api). Place them in a folder which you plan to use to work on the mod. 

   It doesn't have to be the same folder with the framework DLL or `/sfsf` folder; we recommend keeping the mod file and the mod source code in separate places.


# Creating a mod
The SFSF mod is a dynamic-link library written in C++ language. To use the functions provided with the framework, the project must include the framework API interface. It's only necessary to include `sfsf.h` header, the other API headers will be included automatically. The mod can be compiled under different OS families. In this tutorial we'll explain provide examples suited for Windows OS.
## C++ compiler
The mod requires to be compiled with all its dependencies in order to become functional. The framework API uses threading classes, which is missing from the default GCC setup for Windows. We recommend using [this version](https://github.com/niXman/mingw-builds-binaries) to save your time (latest, x32 version, win32-style threads) .
## Creating Makefile 

The default version of makefile for Windows is: 
```
CC = g++
DLL_CFLAGS = -O0 -g -std=c++11 ${WARNS} -Iinclude -DADD_EXPORTS -fpermissive
DLL_LDFLAGS = -shared -static-libgcc -static-libstdc++ -s -Wl,-Bstatic,--whole-archive -lwinpthread -Wl,--no-whole-archive -Wl,--subsystem,windows,--out-implib,lib/example_spell.a
MOD_OBJ = obj/example_spell.o

.PHONY: all clean 

# Default target
all: bin/example_spell.sfm

# Target for cleaning up
clean:
	if exist bin\* del /q bin\*
	if exist lib\* del /q lib\*
	if exist obj\* del /q obj\*

# Target for creating directories
bin lib obj:
	@if not exist "$@" mkdir "$@"

#mod build
obj/example_spell.o: example_spell.cpp | obj
	${CC} ${DLL_CFLAGS} -c "$<" -o "$@"

bin/example_spell.sfm: ${MOD_OBJ} | bin lib
	${CC} -o "$@" ${MOD_OBJ} ${DLL_LDFLAGS}
```

This template can be used to compile any mod using this framework. In order to adapt this makefile for your own code, you should replace `example_spell.cpp` with the name of source file of your mod. 

To alternate the mod output name, it's necessary to replace `example_spell.sfm` with the name of your mod in the lines `all: bin/example_spell.sfm` and `bin/example_spell.sfm: ${MOD_OBJ} | bin lib`


## Building the mod
When everything is ready, you should run the command `mingw32-make` in the folder which contains the source code and makefile via command prompt. The mod file will appear in the `/bin` folder, from where it can be moved to `%Spellforce/sfsf`.
# Spellforce Editor
## Downloading editor
In order to make new custom spell fully operational, you also need to add it to game files. The game data is stored in file _GameData.cff_ which is located in `/data` subfolder within the Spellforce original folder. The _GameData.cff_ can be opened with any game editor. This Chapter will cover how to edit game data with the Spellforce Editor by Hokan-Ashir. It can be downloaded [here](https://github.com/Hokan-Ashir/SFGameDataEditor). 


## Creating a new spell
It's recommended to make a backup of _GameData.cff_ before starting to work on new spell. Launch the Spellforce editor. It will give 5 options. Choose the GameData editor. In new window menu choose File->Open->Select gamedata. Load mode should be set to "Full". 

The Spellforce spells are made of more than one components. In order to make a new spell, you should create new Spell type for it first. In the top left corner expand the dropdown list and pick the category "2054, Spell Type Data".

Now you should proceed on to the category "2002, Spell Data".



2002 Spell Data (spell parameters)
2054 Spell Type Data (spell general logic)
2003 Item General Info
2042 Merchant inventory
2016 Text data



## Creating a scroll with a spell
## Adding the scroll to a merchant