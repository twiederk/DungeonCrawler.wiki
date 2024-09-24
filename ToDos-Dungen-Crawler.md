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
```
Drag & Drop
===========
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\CharacterWidgetTextureRect.gd (1 hit)
	Line  8: 	return data.item_resource is ArmorResource or data.item_resource is WeaponResource
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\World\ActionSlot.gd (1 hit)
	Line 10: 	return data.item_resource is WeaponResource or data.item_resource is SpellResource
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\World\BagSlot.gd (1 hit)
	Line 11: 		return item_resource is WeaponResource or item_resource is SpellResource
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\World\ArmorSlot.gd (1 hit)
	Line 10: 	return data.item_resource is ArmorResource
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\World\BagSlot.gd (2 hits)
	Line 12: 	if data is ArmorSlot:
	Line 13: 		return item_resource is ArmorResource

SpriteSheet
===========
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 146: 	if get_action() is SpellResource:

Animation
=========
  C:\Users\IN57KC\data\Projekte\Godot\DungeonCrawler\godot4\Battle\Battler.gd (1 hit)
	Line 130: 	return get_action() is WeaponResource and get_action().weapon_type == WeaponResource.WeaponType.MELEE_WEAPON

```


# To-Dos
* Checkout branch feature/key-mappings on PC
* install on laptop

  

# Know-How



# Ideas
