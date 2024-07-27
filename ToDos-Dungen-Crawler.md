# Requirements
## Business
* Add picked up items to the inventory (of the character) (UF)
* Display inventory
* Support drag and drop of inventory items
* Support equipping weapons
* Remove gold from HirschhornCastle



## Technical
* Check if hit animation is shown, when player is hit



# To-Dos
* Script of InventoryScreen handles hide an show of InventoryScreen and display of items of character
* Display character image in Inventory Screen
* Display proper weapon in CharacterScreen when weapon of character changed
* Refactor InventoryScreen._input()



# Know-How



# Ideas
* Reduce font size in MessageScroll
* Display damage of weapon in inventory
* CreatureStats should be replaced by CharacterSheet. Which contains all necessary information, like attributes, appearance, inventory etc.
  * Analyse CharacterSheet class of d20framework!!!
* Rename CharacterScreen to PartyScreen
* Rename MessageScroll to MessageScreen
* Create BagSlot which inherits from Slot
  * Remove index from Slot, because it is only required for BagSlot
* BattleEndScreen should have Control node as root node