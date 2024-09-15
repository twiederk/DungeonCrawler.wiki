# Requirements
## Business
* [DONE] Bug: Text in MessageScreen "Leon's turn" must be in German
* When the monsters attack it is to fast. I don't understand what's going on (UF)
  * Display MonsterWidget like CharacterWidget



## Technical



# To-Dos
* Draw current solution of PartyScreen and MonsterScreen
* MonsterScreen is only used in Battle
* PartyScreen is used in Map and Battle
* CharacterWidget is based on creature_stats
* Want to display MonsterWidget on right side of screen, but display weapon to the left of the Monster image, so I need to invert every control
  * different scenes with no inherited base scene,
  * but script with same base scene
* Fix E 0:00:16:0794   CharacterWidget.gd:27 @ _set_texture(): Animation 'dead' doesn't exist.




# Know-How



# Ideas
* Add music to the game. Different music for different places
* Monsters should only drop items they have in their "inventory"
* Dropped items stay with 16-bit size, so monsters can drop up to 4 items which can be placed in one tile on the battlefield
* Remove variable PlayerStats.monster_resources. It is only used for current loot table solution