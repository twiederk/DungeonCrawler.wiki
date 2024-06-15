# Requirements
## Business
* [DONE] Add idle animation to monsters
* [DONE] Add idle animation to characters
* [DONE] Add monsters to Combat



## Technical
* [DONE] Refactor handling combat by replacing process function with handling by signals
* [DONE] Refactor inheritance by turning Creature into CreatureStats and create new base class Battler for Character and Monster
* Replace highlight with focus and Battler.focus() and Battler.unfocus()
* Fix unit tests



# To-Dos
* Replace highlight with focus and Battler.focus() and Battler.unfocus()



# Know-How



# Ideas
* Remove Skeleton sprite from Encounter and delete it totally from game then.
* Add health bar to Character
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
* Sort battlers by initative (see all_battlers.sort_custom(_sort_turn_order_ascending))
* Add red highlight for enemies
* Let highlight blink
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
