# Requirements
## Business
* [DONE] Add skeleton with ranged weapon
* [DONE] Display context-sensitive key controls
 


## Technical
* [DONE] Clean up structure of assets
* [DONE] Lookout for instanceof checks to determine behavior, example if item is WeaponResource: print(item.damage)



# To-Dos


# Know-How



# Ideas
* Update DoD
  * Use pull request to merge code
  * drop Version page, because it is replaced by releases
* Add spell to monster (Skeleton with magic rod)
* Improve attack animation of Leon
* Rename MessageBus to SignalBus
* Add projectile to ranged weapons know. Add has_projectile() to WeaponResource and SpellResource and use here:
```
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 130: 	return get_action() is WeaponResource and get_action().weapon_type == WeaponResource.WeaponType.MELEE_WEAPON
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 146: 	if get_action() is SpellResource:
```