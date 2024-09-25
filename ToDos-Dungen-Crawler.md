# Requirements
## Business
* Add skeleton with ranged weapon
* Improve attack animation of Leon and skeleton
* Display contextsensitive key controls.
  * Create KeyControlScreen to display context sensitive key controls.
  * The shortcuts are registered and unregisterd by the scenes using _ready, _enterTree and _exitTree.



## Technical
* Clean up structure of assets. Move assets to scenes.
* Lookout for instanceof checks to determine behavior, example if item is WeaponResource: print(item.damage)
  * Remove instanceof check by adding method to class


# To-Dos



  

# Know-How



# Ideas
* Add projectile to ranged weapons know. Add has_projectile() to WeaponResource and SpellResource and use here:
```
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 130: 	return get_action() is WeaponResource and get_action().weapon_type == WeaponResource.WeaponType.MELEE_WEAPON
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 146: 	if get_action() is SpellResource:
```