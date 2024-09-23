# Requirements
## Business
* [DONE] When player loses the combat he loses the game and the Start menu should be displayed
* Linda needs spells to cast (UF)
  * Add cast a [spell action](https://github.com/twiederk/DungeonCrawler/wiki/Spells-Concept)
* Create KeyControlScreen to display context sensitive key controls. The shortcuts are registered and unregisterd by the scenes using _ready, _enterTree and _exitTree.



## Technical
* Replace MeleeTargetSelection with RangedTagetSelection of range 1
  * Set range to 1 for all melee weapons
  * Export data to weapon_data.txt
  * Change suffix from csv to txt
  * Update tests
  * Update code
  * Delete MeleeTargetSelection
    * Delete test_MeleeTragetSelection
    * Delete weapon_type argument from TargetSelectionFactory


# To-Dos
* Create SpellScreen
  * Create SpellScreen
    * Control -> CenterContainer -> VBoxContainer
    * add_spell method
      * Add a button with name of spell on it
      * connect button to _on_button_pressed()
    * _on_button_pressed():
      * find spell by id
      * execute spell
      * display RangeTagetSelection
      * display animation of flying magic missile
      * GameSystem.attack()
    * _input():
      * ESC cancel casting
    
  * Display each spell as button with name of spell on it
* Add texture to spell
  * Add to table in database
  * Add to parser

  
# User experience
  * player presses Z-Key to cast a spell (z = zaubern)
  * list of spells is shown
  * player selects spell to cast
  * Area of effect is shown
  * player selects target
  * magic missile flies to target
  * target gets damage


# Know-How



# Ideas
* Remove test stablediffusionweb.com from title image
* Improve quality of title image
* Change suffix of WeaponData.csv and ArmorData.csv to suffix .txt