# Requirements
## Business
* Add ranged weapon to battle
* [DONE] Linda needs a ranged weapon (sling or dart)
* [DONE] Leon needs a ranged weapon (bow)



## Technical



# To-Dos
* Fix: character can move while selecting target
* Battler.degree_to_facing -> delete
* Battler.get_battlefield_position -> delete
* Draw class and sequence diagram 
* Highlight all possible targets
* If only one target is available attack it automatically
* Each weapon has its own TargetSelectionStrategy
  * MeleeWeaponTargetSelectionStrategy
  * RangedWeaponTargetSelectionStrategy
* TargetSelection
  * [DONE] Player presses A to Attack (Angriff)
  * [DONE] TargetStrategy is executed
  * [DONE] When no target is availabe a message is displayed
    * Character can continue with its move
  * When targets are available the crosshair is displayed on the one target
    * The player can use the arrow keys to select between different targets.
    * By pressing space the target is selected
    * Remove crosshair
    * execute attack
  * By pressing ESC the attack is canceled
    * Remove crosshair


# Know-How



# Ideas
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it
* Get rid of Battlefield.character_positions and Battlefield.monster_positions
* Battler gets Battlefield on its creation not as parameter with each Battler.start_turn() call
