# Requirements
## Business
* [DONE] Magic Missile does only 1d4 damage
* Add different projectiles to to ranged weapons.
* Always display area of effect during the turn of the CharacterBattler and if targets get in range put an crosshair on them



## Technical
* Update DoD
  * Use pull request to merge code
  * drop Version page, because it is replaced by releases
* Loot
  * Monsters can drop up to 4 items which can be placed in the tile on the battlefield where the monster was killed
  * Add loot table class, which replaces loot table files
  * Loot can be created out of inventory of monster
  * Remove variable PlayerStats.monster_resources. It is only used for current loot table solution
  * Monster may drop no item



# To-Dos
* Rename bullet_stone to projectile_stone.png
* Replace bullet_magic with projectile_magic_missile.png  (based on image of spell)
* Create projectile_arrow.png (based on weapon_arrow_01.png)
* Create projectile_bolt.png (check weapon_* images)
* Create projectile_acid_splash.png (based on image of spell)
Add has_projectile() to WeaponResource and SpellResource and use here:
```
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 130: 	return get_action() is WeaponResource and get_action().weapon_type == WeaponResource.WeaponType.MELEE_WEAPON
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 146: 	if get_action() is SpellResource:
```


# Know-How



# Ideas
