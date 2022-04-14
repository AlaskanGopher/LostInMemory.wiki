## Dungeon Overview
The Dungeons in LostInMemory will either function in two of different ways:
* Each room is procedurally generated, then procedurally connected to other rooms
* Each room is a prefab, which is procedurally connected to eachother
###### _No matter which option we choose, the first layout of each dungeon will be a prefab, so every player has the same first run_

Each Dungeon will have multiple floors, where the last room on the final floor will be a boss fight. Each floor has a requirement to move onto the next (I.E. Find a Key, Kill all the enemies, Kill "X" Enemy, etc.)

Each Dungeon will have multiple Bosses, and loot tables associated with them.

***
## Dungeon Types

Each Dungeon will represent a unique type (Element):
* Earth
* Forest
* Wind
* Water
* Ice
> * Poison?
> * Undead?
> * Light/Darkness?
* Fire

Each Dungeon will consist of a set number of floors for its first playthrough, subsequent playthroughs will have a randomly chosen amount of floors (Earth may have only 2 floors, but another run will have 6 floors).

***
## Dungeon Enemies

Each Dungeon will have Enemies that reflect there "Type", some examples:
* Earth <- Rock Candy, Living Rock, Boulder, ..
* Fire <- Lavacake, Molten Jelly, Fire Serpent, ..

Some dungeons will have Enemies that are in multiple dungeons.
* Earth <- Turtle, ..
* Water <- Turtle, ..

Most likely enemies will just be reskins (or color changes) from other enemies, but it will add minor diversity.

### Dungeon Bosses

Each Dungeon will have a table of Bosses that will spawn at the end, here are a few examples:
* Earth Dungeon -
> * Giant Jelly: Giant Jelly that will split each time you hit it, and continue to split until a limit has reached. (I.E. Giant Jelly=64, Mega Jelly=32 .. Small Jelly = 1, Dead)
> * Minotaur: Minotaur will charge the player, slow rate of attack, fast movement speed. Every quarter health, will charge player into previous room, where the fight continues there.
> * Rock: Yeah thats it.. a rock.. but its tanky!

Also potentially add rare but funny ones
> * Rock Lobster: It wasn't a rock. It was a rock lobster.