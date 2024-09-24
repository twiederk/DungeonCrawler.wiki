# Requirements
## Business
* [DONE] When player loses the combat he loses the game and the Start menu should be displayed
* Linda needs spells to cast (UF)
  * Add cast a [spell action](https://github.com/twiederk/DungeonCrawler/wiki/Spells-Concept)
* Create KeyControlScreen to display context sensitive key controls. The shortcuts are registered and unregisterd by the scenes using _ready, _enterTree and _exitTree.



## Technical
* [DONE] Replace MeleeTargetSelection with RangedTagetSelection of range 1


# To-Dos
* Delete SpellScreen
* Delete "cast" action as key command
* Create ActionSlot
  * Accept WeaponResource and SpellResource
* Create SpellSlot
* Add texture to spell
  * Add to table in database
  * Add to parser
* Delete all WeaponData.txt.import and ArmorData.txt.import
* Rename "attack" to "action" in Input Map
  

# User experience
  * player presses A key to perform action
  * Area of effect is shown
  * player selects target
  * magic missile flies to target
  * target gets damage


# Know-How



# Ideas
* Remove test stablediffusionweb.com from title image
* Improve quality of title image
* Allow to open test_ArmorData.txt, ArmorData.txt, test_WeaponData.txt and WeaponData.txt in Godot editor
* Always display area of effect during the turn of the CharacterBattler