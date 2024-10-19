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
The mod requires to be compiled with all its dependencies in order to become functional. The framework API uses threading classes, which is missing from the default GCC setup for Windows. 

**NB:** It's obligatory to use 32-bit compiler. Otherwise the compilation would result in an error `Failed to load mod library`.

You could use [this version](https://github.com/niXman/mingw-builds-binaries) to save your time (select the latest version of gcc available, 32 bit architecture, win32-style threads, the latest revision possible, msvcrt runtime).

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

This template can be used to compile any mod using this framework. In order to adjust this makefile for your own code, you should replace `example_spell.cpp` with the name of source file of your mod. 

To alternate the mod output name, it's necessary to replace `example_spell.sfm` with the name of your mod in the lines `all: bin/example_spell.sfm` and `bin/example_spell.sfm: ${MOD_OBJ} | bin lib`


## Building the mod
When everything is ready, you should run the command `mingw32-make` in the folder which contains the source code and makefile via command prompt. The mod file will appear in the `/bin` folder, from where it can be moved to `%Spellforce/sfsf`.
# Spellforce Editor
## Before the start
In order to make new custom spell fully operational, you also need to add it to game files. The game data is stored in file _GameData.cff_ which is located in `/data` subfolder within the Spellforce original folder. The _GameData.cff_ can be opened with any game editor. This Chapter will cover how to edit game data with the Spellforce Editor by shovel_knight. It can be downloaded [here](https://github.com/leszekd25/spellforce_data_editor/tree/with_viewer/bin). 

It's recommended to make a backup of _GameData.cff_ before starting to work on new spell. Launch the Spellforce editor. It will give 5 options. Choose the GameData editor. In new window menu choose File->Open->Select gamedata. Load mode should be set to "Full". It will load thousands of game records grouped into categories. You can switch between different categories using the dropdown list in the top-left corner of the editor.

## Creating a new spell


The Spellforce spells are made of more than one components. In order to make a new spell, first you should create new Spell type for it. Pick the category "2054, Spell Type Data". Make a new Spell type with button Add. Now you should set its parameters (see the screenshot below). Set Spell type ID to 242, Spell flags to 16, Spell magic type to 2, Spell level range 1 to 1. It's necessary to set a Description ID to some value (for example, 2017), because otherwise this spell will crash a game on sight.


![image](https://github.com/user-attachments/assets/59038977-f697-4dad-a538-1149624e9ced)


Now you should proceed on to the category "2002, Spell Data". Add a new spell and set it parameters. Spell type ID should match to the Spell type which you've created above (**242**). Requirements 1 should be set to 0 0 1. Casting time, Recast time, Range should be set to any value above 0. Effect power and Effect range should be put to 100, Faction and Target type both to 1. There are 4 fields below Requirements 4. Those fields could be used for Damage, Secondary Damage, Ticks Count, Time between ticks. You'll access those values via code later.

![image](https://github.com/user-attachments/assets/ea3efecb-aa68-4898-89d9-70c10e50d51f)

It will be convenient to give Spell type its own name. All text strings are stored in category "2016, Text data". Add a new string. This category has got slightly more than 40 000 records, so it will take some time to scroll down. Choose empty record in the bottom. It should have only Language#0 in the right corner. You should pick Language#0 and fill its Text content with anything. Then add new languages up to Language#6 and fill them in the same way. 
![image](https://github.com/user-attachments/assets/96ce9d30-8ac9-44a4-94c6-d830785ec531)

You should record a string number. You can assign it to your Spell type to Spell text ID field. Your spell will get an easily recognizable name. Later you could reuse the same string for another objects, or create new strings for them. It's enough to have a single string for testing purposes.

![image](https://github.com/user-attachments/assets/cc2340fb-09c0-4c60-b711-54fdaf2f4fb4)

## Creating a scroll with a spell

The easiest way to make a spell available for your character is to scribe it down to cheapest scroll possible and give this scroll to some merchant on the default map. The scrolls use two instances: one for a scroll in inventory, and another one for an equipped scroll. 

To create an instance of scroll, you should open category "2003, Item General Info". Add a new item. Set an Item type to 4, this number corresponds to a scroll in inventory. Update an Item name ID to stop the scroll being nameless. Set its buying and selling price to 1.

![image](https://github.com/user-attachments/assets/722ec48a-1bdb-4d29-97d5-e0b0e7dcc5b6)

Now you should link the scroll with a spell. Click a button Add Spell effects for this item. It will turn orange. Click it again. Inside you'll find <no name> value. Click on it and change it to a new spell ID value. Note that it uses Spell ID (**3548**), not Spell type ID (**242**).

![image](https://github.com/user-attachments/assets/07b62e11-afbd-4243-a5b0-d241579fb44b)

Go back to scroll main view. Click Add UI data for this item. The button will go orange. Click it again. Inside you'll find number 1. This field is responsible for scroll parchment background. Fill Item UI handle with **ui_item_spellscroll**. Don't tick Scaled Down mark. Now you should insert another field, it will add number 2. Since we do not want to mess with artwork, we reuse existing icon here. Choose option 2 and fill Item UI handle with **ui_spell_BM_Death_Pain**. It will give scroll a spell icon. 

![image](https://github.com/user-attachments/assets/49410040-a3ba-490f-9feb-790d023b763b)

It's also better to add the requirements to the scroll. Click Add Requirements for this item.

![image](https://github.com/user-attachments/assets/68e2d753-08aa-49e9-933b-bf9c29cc5347)

Click it again after it becomes orange. Inside you'll find a field called Level Level 0. Select it and fill the last number with 1.

![image](https://github.com/user-attachments/assets/ef326a2c-8f0d-45ea-a42e-389caafe1192)

Finally, you should link the scroll with the equipped instance which we'll create a bit later. You should click the button Add Scroll link for this item.

![image](https://github.com/user-attachments/assets/99616a1b-82ac-4c38-89d1-2c806aee110a)

Click it again after it became orange. Inside you'll see two fields. Inventory item ID is already filled with a number, ignore it. 

![image](https://github.com/user-attachments/assets/ccf717b3-7077-4ae1-8747-c88c37b28a6c)

You should fill the second one called Installed item ID with the ID of an equipped instance (because we're planning to create the equipped instance immediately after finalizing inventory one, it's ID most likely going to be **7476**).

The finalized inventory instance of the scroll should look like this:

![image](https://github.com/user-attachments/assets/cc2bbc52-75aa-48b2-b499-2fa396434484)


The inventory instance of the scroll is done. Now you should make an equipped instance of the scroll. Add a new item. Set Item type to 5. This number corresponds to an equipped scroll. Set Item name ID (the same as previous instance of a scroll, or any other string). 

![image](https://github.com/user-attachments/assets/b4632aa7-c430-4451-b038-f44d53e6981b)

Add Spell effects of this item in the same way you did it to previous scroll. But unlike as with previous scroll, you also should Add spell link for this item. Set Effect ID to Spell ID (**3548**).

![image](https://github.com/user-attachments/assets/a6bb954d-8aac-407f-a322-8126fe9108d4)

Then you should set requirements for the scroll. Click twice on Add requirements for this item. You'll find "0 0 0" field inside. Replace the last 0 with 1.

![image](https://github.com/user-attachments/assets/2e0a522c-21d7-4b5d-92d2-4afc593cf472)

You also should add UI. Click on Add UI data for this item. You'll need to fill only one field. Set Item UI handle for this to **ui_spell_BM_Death_Pain**. Tick Scaled down? to be true.

![image](https://github.com/user-attachments/assets/5c70e7b1-2772-40df-86b3-d782b81f7605)

The finalized version of the instance will be looking like this:

![image](https://github.com/user-attachments/assets/e2a90fe6-0768-4cb2-8648-54b50d550628)


## Adding a scroll to a merchant

The scroll is ready to use. It only needs to be put to merchant inventory. Open category "2042, Merchant inventory". Select any merchant which will be convenient to reach, set Item ID to the first ID of your scroll (**7475**) and click the Insert button. The current version of SF Editor shows error message when you click on merchant inventory with mouse, so be careful about that.

![image](https://github.com/user-attachments/assets/229dc836-a0fe-440f-a585-d5c2ec2bf8b8)

The saving is done as two steps process. You choose gamedata first (of course, it should be _GameData.cff_) and then you have to confirm that you're saving the new version by hitting "OK" button. It's easy to get tricked and not save it after the first dialogue box.

![image](https://github.com/user-attachments/assets/323b81f4-d1b9-484e-b557-a2963c25c74d)

The spell is ready to be bought. For testing purpose we choose Offensive Mind Magic Merchant, who stands in Marketplace map next to the Humans 1 spawnpoint.

![image](https://github.com/user-attachments/assets/33400c7c-26c9-4282-88bb-257d09042683)

It works. Your character can buy a scroll and learn the new spell. Now this scroll can be used indefinitely even if the mod was recompiled as long as the spell with the given ID keeps existing.