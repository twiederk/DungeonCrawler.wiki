# Requirements
## Business
* Add ranged weapon to battle
* Linda needs a ranged weapon (sling or dart)
* Leon needs a ranged weapon (bow)



## Technical



# To-Dos
* Add weapon type to weapon resource
  * enum Weapon_Type MELEE_WEAPON, RANGED_WEAPON
* Each weapon has its own TargetSelectionStrategy
  * MeleeWeaponTargetSelectionStrategy
  * RangedWeaponTargetSelectionStrategy
* TargetSelection
  * Player presses A to Attack (Angriff)
  * Then the TargetStrategy is executed
  * A crosshair is displayed on the target.
  * The player can use the arrow keys to select between different targets.
  * By pressing space the target is selected and the attack gets executed.
* Press N to go to next character (nächster Charakter)
* Review battle in Pool of Radiance and in modern JRPG games



# Know-How



# Ideas
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it

