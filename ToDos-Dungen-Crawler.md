# Requirements
## Business
* Add spell to monster (Skeleton with magic rod)
* Magic Missile does only 1d4 damage
* Add projectile to ranged weapons know. Add has_projectile() to WeaponResource and SpellResource and use here:
```
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 130: 	return get_action() is WeaponResource and get_action().weapon_type == WeaponResource.WeaponType.MELEE_WEAPON
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 146: 	if get_action() is SpellResource:
```
* Always display area of effect during the turn of the CharacterBattler and if targets get in range put an crosshair on them
* Create Range class
  * use real range data from D&D (feet = ft.)
  * add method to convert D&D range in battlefield squares
    * battlefield square = 10 ft x 10 ft
  * Add Range class to WeaponResource and SpellResource  
* Loot
  * Monsters can drop up to 4 items which can be placed in the tile on the battlefield where the monster was killed
  * Add loot table class, which replaces loot table files
  * Loot can be created out of inventory of monster
  * Remove variable PlayerStats.monster_resources. It is only used for current loot table solution
  * Monster may drop no item



## Technical
* Update DoD
  * Use pull request to merge code
  * drop Version page, because it is replaced by releases



# To-Dos



# Know-How



# Ideas
