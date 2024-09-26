# Requirements
## Business
* Add skeleton with ranged weapon
* Improve attack animation of Leon and skeleton
* [DONE] Display context-sensitive key controls
 


## Technical
* Clean up structure of assets
  * Move assets to scenes
  * Move Weapon- Armor- and SpellData to data directory
  * Monster drop their weapon
  * Delete loot implementation and json files
* [DONE] Lookout for instanceof checks to determine behavior, example if item is WeaponResource: print(item.damage)



# To-Dos

  

# Know-How



# Ideas
* Rename MessageBus to SignalBus
* Add projectile to ranged weapons know. Add has_projectile() to WeaponResource and SpellResource and use here:
```
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 130: 	return get_action() is WeaponResource and get_action().weapon_type == WeaponResource.WeaponType.MELEE_WEAPON
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 146: 	if get_action() is SpellResource:
```