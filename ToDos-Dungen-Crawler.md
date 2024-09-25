# Requirements
## Business
* Add skeleton with ranged weapon
* Improve attack animation of Leon and skeleton
* Display contextsensitive key controls.
  * Create KeyControlScreen to display context sensitive key controls.
  * The shortcuts are registered and unregisterd by the scenes using _ready, _enterTree and _exitTree.



## Technical
* Clean up structure of assets. Move assets to scenes.
* [DONE] Lookout for instanceof checks to determine behavior, example if item is WeaponResource: print(item.damage)



# To-Dos
* Add key controls for Battle
  * movement
  * action
  * select target
* Send array of key controls in signal
* Add background to KeyControlScreen
* Reduce font size in KeyControlScreen
* Add border to each label

  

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