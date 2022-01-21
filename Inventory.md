# Player Inventory

The player character has access to an inventory for storing items found during gameplay. Additional forms of persistent storage may also be available.

## Capacity

First, let's discuss inventory capacity. Most role-playing games _limit_ their inventory capacity, usually by _carry weight_ (often based on the character's _Strength_ attribute) and sometimes also by _space_, in case the inventory is represented as a 2D grid with a limited number of cells (_Diablo_, _Arcanum_, most MMORPGs...). This has the following effects on the game:

* Increased RPG "realism" - a weak character isn't able to carry as much as a strong one.
* More control over the game's [economy](Economy) - if the player can't just loot everything and dump it at a vendor, the amount of money they can make in the game is limited. The player also has to decide which items are worth taking (usually by estimating the weight/price ratio of items).
* In some games, it also limit's the player's range of options, as they can't carry _every_ available weapon, armor, etc. and have to chose the PC's loadout more carefully.

However, it also has a strong _negative_ effect in that the inventory management "mini-game" isn't at all fun. If the player finds something interesting in the world, they often don't realize the full value of that item - especially at the beginning of the game. In games with [crafting](Crafting) like _Voyage_, useful ingredients are often not recognized before obtaining the relevant recipe. Games often get around this by either making all the information available in advance (for example in the item's description) or by making these items very light and/or scaling the character's carry weight up way beyond "realistic" levels.

In games with [companion characters](Companions), this is often less of an issue as many individual inventories are available. However, it can (and usually does) force the player to take on companions that they don't want, just for the sake of offloading some of their encumbrance.

Since _Voyage_ features rich [crafting](Crafting) elements and limited or no access to [companions](Companions) (_TBD_), the game is currently designed with an **unlimited inventory**. Players can pick up as much stuff as they want and carry it around without any negative effects from encumbrance. This frees the players to explore and loot everything, but comes with its own set of challenges. There are a few complementary mechanics that aim to address the biggest problems created by this design decision:

* Limited vendor funds (prevents players from converting loot into infinite currency) - see [Economy](Economy)
* Items breaking down (high-value loot from defeated enemies (e.g. weapons) is often in unusable condition and only provides parts for crafting)
* _TBD_