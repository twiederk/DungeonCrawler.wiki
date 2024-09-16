# Requirements
## Business
* Add ranged weapon to battle
* [DONE] Linda needs a ranged weapon (sling or dart)
* [DONE] Leon needs a ranged weapon (bow)



## Technical



# To-Dos
* Each weapon has its own TargetSelectionStrategy
  * MeleeWeaponTargetSelectionStrategy
  * RangedWeaponTargetSelectionStrategy
* TargetSelection
  * Player presses A to Attack (Angriff)
  * Then the TargetStrategy is executed
  * A crosshair is displayed on the target.
  * The player can use the arrow keys to select between different targets.
  * By pressing space the target is selected and the attack gets executed.
    * Remove crosshair
  * By pressing ESC the attack is canceled
    * Remove crosshair
  * When no target is availabe a message is displayed



# Know-How



# Ideas
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it
* Get rid of Battlefield.character_positions and Battlefield.monster_positions

