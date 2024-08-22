In this chapter you'll find an explanation how to create an AoE spell providing bonus modifier to the armor rating of creatures belonging to the same faction as the spellcaster in a given radius. The chapter is written under assumption that you're already familiar with the concepts explained in Chapter 1, so we won't stop over a mod initialization or spell handlers. If you have any questions, please refer back to the previous chapter for clarification.

Cheat sheet

1. Before the start
2. Making AoE spell (working with iterators)
3. Using refresh handler
4. Modifying a figure's statistic

# Before the start

The Shieldwall affects specific amount of figures around the spellcaster

The spell of a Shieldwall will be made of two parts. From an engine perspective, those parts will be two independent spells governed by two independent spell types. The first part will implement the spell activation, this spell will be linked to the scroll which the character uses in order to cast a spell. This part will implement AoE mechanism of the spell, and it will cease to exist immediately after individual effects are applied to targets.

The second part will control the individual effect of the Shieldwall. It will apply a buff to figure's armor rating, and remove this buff after the timer passes. The example is written with the idea that the spell can't be applied again to the same target until it expired. However, it's possible to implement it in another way. The spell could be made to reset its duration if it's casted to a figure already under the effect of Shieldwall.

# Code part
## Making AoE spell
## Using refresh handler
## Modifying a figure's statistic

The full source code of this example is available [here](https://github.com/muddykat-tech/Spellforce-Spell-Framework/blob/master/examples/shield_wall/shield_wall.cpp).