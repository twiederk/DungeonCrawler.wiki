# Requirements
## Business
* [DONE] Add ranged weapon to battle
* [DONE] Linda needs a ranged weapon (sling or dart)
* [DONE] Leon needs a ranged weapon (bow)



## Technical



# To-Dos
* Remove facing from CharacterBattler
* Remove hitbox (red square) from CharacterBattle
* Battler.degree_to_facing -> delete
* Battler.get_battlefield_position -> delete
* Draw class and sequence diagram 



# Know-How



# Ideas
* Display different projecttiles for different weapons and spells
* projectiles should have different velocity for different weapons
* attack animation should be played when player shoots with ranged weapon
* How to use Hurtbox of Battler to handle attacks and damage?
* Highlight all possible targets
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it
* Get rid of Battlefield.character_positions and Battlefield.monster_positions
* Battler gets Battlefield on its creation not as parameter with each Battler.start_turn() call
* Selection of targets could be better with the arrow keys
* Bug: All monsters are killed. By pressing N-key for next character always Linda stays in turn.
* If all monsters are killed characters should have unlimited movement