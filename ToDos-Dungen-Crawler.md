# Requirements
## Business
* [DONE] When player loses the combat he loses the game and the Start menu should be displayed
* Linda needs spells to cast (UF)
* Create KeyControlScreen to display context sensitive key controls. The shortcuts are registered and unregisterd by the scenes using _ready, _enterTree and _exitTree.



## Technical
* [DONE] Replace MeleeTargetSelection with RangedTagetSelection of range 1


# To-Dos
* Magic Missile always hits its target
* Display different projectile for SpellResource
* Rename "attack" to "action" in Input Map
* Create Range class
  * use real range data from D&D (feet = ft.)
  * add method to convert D&D range in battlefield squares
    * battlefield square = 10 ft x 10 ft
  * Add Range class to WeaponResource and SpellResource  
* Delete all WeaponData.txt.import and ArmorData.txt.import
  
  

# Know-How



# Ideas
* Lookout for instanceof checks to determine behavior, example if item is WeaponResource: print(item.damage)
  * Remove instanceof check by adding method to class
* Remove test stablediffusionweb.com from title image
* Improve quality of title image
* Allow to open test_ArmorData.txt, ArmorData.txt, test_WeaponData.txt and WeaponData.txt in Godot editor
* Always display area of effect during the turn of the CharacterBattler