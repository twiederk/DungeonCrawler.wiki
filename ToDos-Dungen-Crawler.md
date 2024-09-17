# Requirements
## Business
* Add ranged weapon to battle
* [DONE] Linda needs a ranged weapon (sling or dart)
* [DONE] Leon needs a ranged weapon (bow)



## Technical



# To-Dos
* Draw crosshair on top of targets
* Move duplicate code from TargetSelection implementations to TargetSelection
* Remove facing from CharacterBattler
* Remove hitbox (red square) from CharacterBattle
* Battler.degree_to_facing -> delete
* Battler.get_battlefield_position -> delete
* Draw class and sequence diagram 



# Know-How



# Ideas
* Highlight all possible targets
* Display projectile of ranged weapon
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it
* Get rid of Battlefield.character_positions and Battlefield.monster_positions
* Battler gets Battlefield on its creation not as parameter with each Battler.start_turn() call
