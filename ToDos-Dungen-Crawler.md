# Requirements
## Business
* Add picked up items to the inventory (of the character) (UF)
* Remove gold from HirschhornCastle



## Technical



# To-Dos
* Check if hit animation is shown, when player is hit
* Requirements
  * Press 1 to display inventory of Leon
  * Press 2 to display inventory of Linda
  * Inventory Sheet
    * Display character name as heading
    * Display character image
    * Display 16 items of bag
    * Display used weapon
    * Support drag an drop to support switch items in bag and with weapon
* Create Inventory as part of CreatureStats
  * Add add_item() to inventory
  * The inventory should emit signals like CreatureStats do
* When item is picked up it is added to the characters inventory
* Create InventorySheet scene
  * Add InventorySheet scene to maps and battle
  * Script of InventoryScreen handles hide an show of InventoryScreen and display of items of character
  * Create Slot scene
  * Create Weapon and Bag Slot
  * Implement Drag and Drop
* Implement switching of weapons
* Add padding between the bag slots 
* Refactor InventoryScreen._input()




# Know-How



# Ideas
* Reduce font size in MessageScroll
* Display damage of weapon in inventory
* CreatureStats should be replaced by CharacterSheet. Which contains all necessary information, like attributes, appearance, inventory etc.
  * Analyse CharacterSheet class of d20framework!!!
* Rename CharacterScreen to PartyScreen
* Rename MessageScroll to MessageScreen