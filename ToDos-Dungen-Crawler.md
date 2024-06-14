# Requirements
## Business
* [DONE] Add idle animation to monsters
* [DONE] Add idle animation to characters
* Add health bar to Character



## Technical
* Fix unit tests
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder



# To-Dos
* Add SpriteFrame to SkeletonChief
* Remove Skeleton sprite from Encounter and delete it totally from game then.
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
* Check if signals are used properly, like signal dead.
* Remove debugger erros (Encounter.gd, Location.gd) and warnings


# Know-How



# Ideas
