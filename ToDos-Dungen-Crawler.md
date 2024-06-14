# Requirements
## Business
* [DONE] Add idle animation to monsters
* [DONE] Add idle animation to characters
* Add monsters to Combat



## Technical
* Fix unit tests



# To-Dos
* Move all logic from Creature to Battler
* Turn creature to hold only stats
* Create Battler script to hold code shared by Character and Monster
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
* Check if signals are used properly, like signal dead.
* Replace highlight with focus and Battler.focus() and Battler.unfocus()
* Add red highlight for enemies
* Let highlight blink



# Know-How



# Ideas
* Remove Skeleton sprite from Encounter and delete it totally from game then.
* Add health bar to Character
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
