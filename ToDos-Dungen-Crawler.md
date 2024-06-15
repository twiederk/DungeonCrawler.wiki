# Requirements
## Business
* [DONE] Add idle animation to monsters
* [DONE] Add idle animation to characters
* [DONE] Add monsters to Combat



## Technical
* [DONE] Refactor handling combat by replacing process function with handling by signals
* [DONE] Refactor inheritance by turning Creature into CreatureStats and create new base class Battler for Character and Monster
* [DONE] Replace highlight with focus and Battler.focus() and Battler.unfocus()



# To-Dos



# Know-How



# Ideas
* Fix unit tests
* Turn indicator
  * render behind current battler
  * render in front of a other battlers
  * render in green for characters
  * render in red for monsters
  * blink
* Remove all singles (Encounter, Person) and use sprite sheet instead
* Add health bar to Character
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
* Sort battlers by initative (see all_battlers.sort_custom(_sort_turn_order_ascending))
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
