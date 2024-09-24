# Requirements
## Business
* [DONE] When player loses the combat he loses the game and the Start menu should be displayed
* Linda needs spells to cast (UF)
  * Add cast a [spell action](https://github.com/twiederk/DungeonCrawler/wiki/Spells-Concept)
* Create KeyControlScreen to display context sensitive key controls. The shortcuts are registered and unregisterd by the scenes using _ready, _enterTree and _exitTree.



## Technical
* [DONE] Replace MeleeTargetSelection with RangedTagetSelection of range 1


# To-Dos
* Add texture to spell
  * Add to table in database
  * Add to parser
* Create at least three spells: Magic Missile, Acid Splash, Acid Arrow
* Create ActionSlot
  * Accept WeaponResource and SpellResource
* Create SpellSlot
* Add action property to CreatureStats
* Add spells property to CreatureStats
* Rename "attack" to "action" in Input Map
* Create Range class
  * use real range data from D&D (feet = ft.)
  * add method to convert D&D range in battlefield squares
    * battlefield square = 10 ft x 10 ft
  * Add Range class to WeaponResource and SpellResource  
* Delete all WeaponData.txt.import and ArmorData.txt.import
  
  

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