# Requirements
## Business
* [DONE] Add idle animation to monsters
* [DONE] Add idle animation to characters
* Add monsters to Combat



## Technical
* Fix unit tests



# To-Dos
* Remove Combat._process(), use signal turn_endend instead
```
Linda rolls attack die [3]
...and misses.
Skeleton.action()
Leon rolls attack die [8]
...and misses.
```
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
* Replace highlight with focus and Battler.focus() and Battler.unfocus()



# Know-How



# Ideas
* Remove Skeleton sprite from Encounter and delete it totally from game then.
* Add health bar to Character
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
* Sort battlers by initative (see all_battlers.sort_custom(_sort_turn_order_ascending))
* Add red highlight for enemies
* Let highlight blink
