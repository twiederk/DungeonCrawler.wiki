# Requirements
## Business
* [DONE] Add armor and weapons for Linda and Leon in Hirschhorn Castle
* [DONE] Add passing of items between character using drag and drop in conjunction with inventory and character screen
* Hide and show inventory based on number keys of character only (get grid of pressing the "I" key first)


## Technical
* Remove Orphans from GUT tests
* [DONE] Support german umlaute in MS Access export
* [DONE] Rename *.txt files to *.csv files


# To-Dos
* Hide and show inventory based on number keys of character only (get grid of pressing the "I" key first)
  * variable is initialized with zero
  * when a number is pressed and it is different from the current value in PlayerStats then display InventoryScreen and init it with this value
  * when a number is pressed and it is same as currentvalue in PlayerStats hide InventoryScreen and set PlayerStats value to zero
  * try to use static variable in InventoryScreen instead of global in PlayerStats
* Remove PlayerStats.display_item_pickup_screen
* export project to create release artifact





# Know-How



# Ideas
* Way to armoury is blocked by door or guard until party talks to lord of Hirschhorn
* Support removing an weapon or armor from a Weapon- or ArmorSlot
