# Requirements
## Business
* Reduce font size in MessageScroll
* Display damage of weapon in inventory
* Fix display of item name
* Walls are often build from secret door tile, use normal wall instead
* Create armor resources out of DnD5 spread sheet



## Technical
* Rename CharacterScreen to PartyScreen
* Rename MessageScroll to MessageScreen
* Analyse if the script of an Inherited scene can be exchanged
  * Make a BaseScene with a label
  * Add a script to this scene which sets the label
  * Create a scene from the BaseScene
  * Create a script which inherits form the script of the base scene
    * This script changes the label
* Create Battler scene and inherit Monster (MonsterBattler) and Character (CharacterBattler) from it
  * replace `const scene = preload` with `@export var`
* Create BagSlot which inherits from Slot
  * Remove index from Slot, because it is only required for BagSlot
* Create Base Map scene and inherit all Maps from it
  * HirschhorCastleMap, HirschornVillage(Map), OldMineMap, GoldhausenMap, WorldMap
* Remove AnimationPlayer from Character and Monster. Instead play sound diretly with AudioStreamPlayer



# To-Dos



# Know-How



# Ideas
