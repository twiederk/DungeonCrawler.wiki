# Requirements
## Business
* Add skeleton with ranged weapon
* Improve attack animation of Leon and skeleton
* [DONE] Display context-sensitive key controls
 


## Technical
* Clean up structure of assets
* [DONE] Lookout for instanceof checks to determine behavior, example if item is WeaponResource: print(item.damage)



# To-Dos
* Clean up structure of assets
  * Move Weapon- Armor- and SpellData to data directory
  * Move `Assets\graphics\sprites\items\armor` to `World\Items\Armor`
    * Update path in ArmorData
    * Check for static items
  * Move `Assets\graphics\sprites\items\weapon` to `World\Items\Weapon`
    * Update path in WeaponData
    * Check for static items
  * Move `Assets\graphics\sprites\items\good` to `World\Items\Good`
    * Check for static items
  * Move `Assets\graphics\sprites\spells` to `World\Items\Spells`
    * Update path in SpellData
  * Move `Assets\graphics\sprites\Skeleton*` to `Battle\Monster`
  * Move `Assets\graphics\sprites\Fighter|Mage` to `Battle\Character`
  * Rename hit, crosshair, stone_bullet, magic_bullet to upper camel case
  * Clear `Assets\Audio` and delete it
  * Clera `Assets\graphics`and delete it
  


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