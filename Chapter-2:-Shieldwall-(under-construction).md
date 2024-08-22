In this chapter you'll find an explanation how to create an AoE spell providing bonus modifier to the armor rating of creatures belonging to the same faction as the spellcaster in a given radius. The chapter is written under assumption that you're already familiar with the concepts explained in Chapter 1 and Chapter 0, so we won't stop over a mod initialization or spell handlers. If you have any questions, please refer back to the previous chapters for clarification.

Cheat sheet

1. Before the start
2. Making AoE spell (working with iterators)
3. Using refresh handler
4. Modifying a figure's statistic

# Before the start

The Shieldwall affects specific amount of figures around the spellcaster. Those figures must belong to the same team as the spellcaster. The spell adds a percentile modifier to target's armor rating. The effect lasts for certain amount of time specified in milliseconds.  The spell can't affect the targets which are already under its effect.

From an engine perspective, the Shieldwall will be made of two independent spells. Those spells are governed each by their own spell type. The first part will implement the spell activation. Let's call this part the Shieldwall Group The Shieldwall Group should be linked to the scroll which the character uses in order to cast a spell. This part will implement AoE mechanism of the spell. The first spell will cease to exist immediately after individual effects are applied to targets.

The second part will control the individual instances of the Shieldwall. Let's call this spell simply Shieldwall. It will apply a buff to figure's armor rating, and remove this buff after specified amount of time passes. This tutorial shows how to design a spell which can't be re-applied again to the same target until its effect expired. However, it's possible to implement it in another way. The spell could be made to reset its duration if it's casted to a figure which is being under the effect of Shieldwall already.

This tutorial will use two new spell types (0xf3 = 243, 0xf4 = 244), and two new spell job numbers (0xaa = 170, 0xab = 171) in order to avoid interference with other examples. However, this isn't obligatory requirement. Feel free to work with new spells in a way which fits you personally. Also, if you have completed Chapter 0, you might re-link the Shieldwall spell (its first component) to a scroll which you have created before. It doesn't really matter in this case, and it will significantly shorten the preparations, because this scroll already exists and already equipped to your character.

In order to make Shieldwall AoE spell centered on the spellcaster, it should have Spell Flags set to 25. Remember that Spell Type needs to have Description ID filled with some number (2017, for example), otherwise it will cause the error on sight.

![image](https://github.com/user-attachments/assets/a9d216e8-f062-48b9-b695-86a7d0875fcc)

Spell UI Handle isn't obligatory, but it gives a spell its own icon visible on a character UI. We don't have own art, so we use existing one for this.

The Shieldwall Group spell should have all parameters set like this. Spell radius operates with the same game units as spell range, so 16 isn't a small value. 

![image](https://github.com/user-attachments/assets/3b7311f2-a03f-4ee3-8b5f-ff200049d74a)

The linked spell ID is the ID of the individual Shieldwall spell (usually, +1 of Shieldwall group ID).

The individual Shieldwall spell should look like this.

![image](https://github.com/user-attachments/assets/f5fdc91d-10e7-4602-b637-371af3447568)





# Code part


## Initial declarations

This part offers a little new to what we know already. You should include `sfsf.h` and other libraries (stdio, windows for code under Windows OS) to your module. It's necessary declare pointers to the Spellforce framework and functions groups to acces them later.  However, we're going to use two new Spell Types and Spell Jobs simultaneously. We're also going to use them a bit more extensively in order to properly simulate spell refresh behaviour. Let's define Spell Types and Spell Jobs with macros.

```
#define SHIELD_WALL_GROUP_LINE 0xf3
#define SHIELD_WALL_GROUP_JOB 0xaa
#define SHIELD_WALL_LINE 0xf4
#define SHIELD_WALL_JOB 0xab
```

## Initialization

We have to declare three main functions which make the mod operational. The function to load the mod as a DLL within the OS (`WINAPI DllMain`). The function to register the mod within the framework (`__declspec(dllexport) *RegisterMod`). The function to initialize the mod `('__declspec(dllexport) *InitModule')`.

Because we operate with two independent spells instead of one, let's expand the `*InitModule` function.
```
    SFSpell *shield_wall_group_spell = registrationAPI->registerSpell(SHIELD_WALL_GROUP_LINE); // using macro instead of directly setting number
    registrationAPI->linkTypeHandler(shield_wall_group_spell, &shield_wall_group_type_handler);
    registrationAPI->linkEffectHandler(shield_wall_group_spell, SHIELD_WALL_GROUP_JOB, &melee_group_ability_effect_handler);
    registrationAPI->linkRefreshHandler(shield_wall_group_spell, &shield_wall_group_refresh_handler);
```

We use handlers of three types. Type and Effect are familiar for us. Refresh handler is something new. This handler is used for cases when spell is applied to a target while another instance of the same Spell Type is already affecting the target. The refresh handler should be called manually within spell effect implementation (spell effect handler). Refresh handler can be used to check whether it's valid to allow the spell to figure or not. Alternatively, it can be used to clear the previous instance of the spell from the target, effectively resetting the spell duration.

It's also worth of mentioning, that we named shield wall effect handler as melee_group_ability_effect handler. We do so, because this implementation could be used as a template for any other spell which has the same core logic as the Shieldwall.

The registration of individual Shieldwall spell is done as usual. We declare SFSpell pointer and link three handlers (type, effect, end) to it. 

```
    SFSpell *shield_wall_spell = registrationAPI->registerSpell(SHIELD_WALL_LINE);
    registrationAPI->linkTypeHandler(shield_wall_spell, &shield_wall_type_handler);
    registrationAPI->linkEffectHandler(shield_wall_spell, SHIELD_WALL_JOB, &shield_wall_effect_handler);
    registrationAPI->linkEndHandler(shield_wall_spell, &shield_wall_end_handler);
```

The full code for InitModule will be this:
```
extern "C" __declspec(dllexport) void InitModule(SpellforceSpellFramework *framework)
{
    sfsf = framework;
    spellAPI = sfsf->spellAPI;
    toolboxAPI = sfsf->toolboxAPI;
    figureAPI = sfsf->figureAPI;
    iteratorAPI = sfsf->iteratorAPI;
    registrationAPI = sfsf->registrationAPI;

    SFSpell *shield_wall_group_spell = registrationAPI->registerSpell(SHIELD_WALL_GROUP_LINE);
    registrationAPI->linkTypeHandler(shield_wall_group_spell, &shield_wall_group_type_handler);
    registrationAPI->linkEffectHandler(shield_wall_group_spell, SHIELD_WALL_GROUP_JOB, &melee_group_ability_effect_handler);
    registrationAPI->linkRefreshHandler(shield_wall_group_spell, &shield_wall_group_refresh_handler);

    SFSpell *shield_wall_spell = registrationAPI->registerSpell(SHIELD_WALL_LINE);
    registrationAPI->linkTypeHandler(shield_wall_spell, &shield_wall_type_handler);
    registrationAPI->linkEffectHandler(shield_wall_spell, SHIELD_WALL_JOB, &shield_wall_effect_handler);
    registrationAPI->linkEndHandler(shield_wall_spell, &shield_wall_end_handler);
}
```

## Making AoE spell
## Using refresh handler
The refresh handler must be declared in the following way:

`int __thiscall shield_wall_group_refresh_handler(SF_CGdSpell *_this, uint16_t spell_index)`

## Modifying a figure's statistic

The full source code of this example is available [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/master/examples/shield_wall/shield_wall.cpp).