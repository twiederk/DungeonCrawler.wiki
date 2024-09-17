# Requirements
## Business
* Add ranged weapon to battle
* [DONE] Linda needs a ranged weapon (sling or dart)
* [DONE] Leon needs a ranged weapon (bow)



## Technical



# To-Dos
* Fix: character can move while selecting target
* Allow to select previous target by pressing "left arrow"
* Remove facing from CharacterBattler
* Battler.degree_to_facing -> delete
* Battler.get_battlefield_position -> delete
* Draw class and sequence diagram 
* Highlight all possible targets
* Each weapon has its own TargetSelectionStrategy
  * MeleeWeaponTargetSelectionStrategy
  * RangedWeaponTargetSelectionStrategy



# Know-How



# Ideas
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it
* Get rid of Battlefield.character_positions and Battlefield.monster_positions
* Battler gets Battlefield on its creation not as parameter with each Battler.start_turn() call
