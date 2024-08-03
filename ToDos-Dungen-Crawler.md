# Requirements
## Business
* [DONE] Add ArmorSlot to InventoryScreen
* [DONE] Display version on WorldMap


## Technical
* Create armor resources out of DnD5 spread sheet
* Add logger to get rid of out commented print statement
* GameSystem should be an autoload
  * remove it from battle
  * remove signal battler_attacked, instead call GameSystem autoload directly
* Update GUT
* Rename Slot.set_property


# To-Dos
* Create armor resources out of DnD5 spread sheet
  * Support german umlaute in MS Access export
  * Rename *.txt files to *.csv files
  * Implement import from ArmorData.txt using TDD



# Know-How
* Linda and Leon should pick up equipment in Hirschhorn Castle
  * Item scenes must use ItemResources created from ItemData (loaded from spread sheet)
  * It must be possible to pass items between characters



# Ideas
