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
* Requirements
  * [DONE] Press 1 to display inventory of Leon
  * [DONE] Press 2 to display inventory of Linda
  * Inventory Sheet
    * [DONE] Display character name as heading
    * Display character image
    * [DONE] Display 16 items of bag
    * [DONE] Display used weapon
    * [DONE] Support drag an drop to support switch items in bag and with weapon
* [DONE] Create Inventory as part of CreatureStats
  * [DONE] Add add_item() to inventory
  * [DONE] The inventory should emit signals like CreatureStats do
* [DONE] When item is picked up it is added to the characters inventory
* Create InventorySheet scene
  * Add InventorySheet scene to maps and battle
  * Script of InventoryScreen handles hide an show of InventoryScreen and display of items of character
  * [DONE] Create Slot scene
  * [DONE] Create Weapon and Bag Slot
  * [DONE] Implement Drag and Drop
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