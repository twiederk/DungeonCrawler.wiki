# Requirements
## Business
* Add health bar to Character
* Add idle animation to all monsters
* Add idle animation to characters



## Technical
* Display sprites more clearly (nearest?)
* Fix unit tests
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder



# To-Dos
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
* Check if signals are used properly, like signal dead.
* Remove debugger erros (Encounter.gd, Location.gd) and warnings


# Know-How



# Ideas
