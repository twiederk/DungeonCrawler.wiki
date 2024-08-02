# Requirements
## Business
* [DONE] Display damage of weapon in inventory
* [DONE] Walls are often build from secret door tile, use normal wall instead
* [DONE] Reduce font size in MessageScroll
* [DONE] Remove item name from InventoryScreen
* [DONE] Add background to InventoryScreen



## Technical
* [DONE] Analyse if the script of an Inherited scene can be exchanged
* [DONE] Create Base Map scene and inherit all Maps from it
  * [DONE] HirschhorCastleMap, HirschornVillage(Map), OldMineMap, GoldhausenMap, WorldMap
* [DONE] Rename MessageScroll to MessageScreen
* [DONE] BattleEndScreen should have Control node as root node
* [DONE] Rename CharacterScreen to PartyScreen
* [DONE] Create Battler scene and inherit Monster (MonsterBattler) and Character (CharacterBattler) from it
* [DONE] Create BagSlot which inherits from Slot
  * [DONE] Remove index from Slot, because it is only required for BagSlot
* [DONE] Remove AnimationPlayer from Character and Monster. Instead play sound directly with AudioStreamPlayer



# To-Dos



# Know-How



# Ideas
* replace `const scene = preload` with `@export var`
* Create armor resources out of DnD5 spread sheet
* Implement separate Sound class to play audio files in game
* Display information in different colors in MessageScreen
