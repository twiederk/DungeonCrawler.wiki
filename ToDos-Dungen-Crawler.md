# Requirements
## Business
* Reduce font size in MessageScroll
* Display damage of weapon in inventory
* Fix display of item name
* Walls are often build from secret door tile, use normal wall instead
* Create armor resources out of DnD5 spread sheet



## Technical
* [DONE] Analyse if the script of an Inherited scene can be exchanged
* [DONE] Create Base Map scene and inherit all Maps from it
  * [DONE] HirschhorCastleMap, HirschornVillage(Map), OldMineMap, GoldhausenMap, WorldMap
* [DONE] Rename MessageScroll to MessageScreen
* [DONE] BattleEndScreen should have Control node as root node
* Rename CharacterScreen to PartyScreen
* Create Battler scene and inherit Monster (MonsterBattler) and Character (CharacterBattler) from it
  * replace `const scene = preload` with `@export var`
* Create BagSlot which inherits from Slot
  * Remove index from Slot, because it is only required for BagSlot
* Remove AnimationPlayer from Character and Monster. Instead play sound directly with AudioStreamPlayer



# To-Dos
* BattleEndScreen should have Control node as root node
  * Continue Button does not work
  * Size of Panel is wrong



# Know-How



# Ideas
