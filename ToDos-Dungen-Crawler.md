# Requirements
## Business
* Complete quest with skeletons in old mine
  * Lord of Hirschhorn congrats player when skeleton chief is killed
  * Improve KoboldCaveMap
    * Layout
    * Encounters
  * Improve HirschhornCastleMap
    * Rooms and walls
* Improve readability of text (see [bradley video](https://www.youtube.com/watch?v=LOhfqjmasi0&list=PLqd33NMgrBvOQYPTHoCEaJ0CjwnOvETaC&index=5&t=3643s))



## Technical
* [DONE] Move Combat.TILE_SIZE to Battlefield.TILE_SIZE
* Use CreatureResources for Monsters and Characters
  * Replace dictionary of PlayerStats with CreatureStats
    * Refactor CombatInit.create_charactors to use CreatureStats
    * Delete dictionary of character data in Stats.gd
    * Refactor CombatInit.create_monsters to use CreatureStats, which are created out of MonsterResource.to_creature_stats()
    * Create a method in CombatInit, which creates Battlers out of CreatureStats, call it twice for characters and monsters
    * Move functionallity from CombatInit to Battlefield
* Restructure tests
  * use only on directory for all tests
  * Tests, which instanciate a scene get the suffix Scene



# To-Dos
* exported project to create release artifact
* Remove unused font

* test_Character.gd => instantiate()
* test_GameSystem.gd => instantiate()
* test_FogOfWarScene.gd => instantiate()
* test_MonsterScene.gd => instantiate()



# Know-How



# Ideas
* Rename Combat to Battle
* Battlefield.TILE_SIZE should only be used in Battlefield script
  * Remove dependencies from Battler, Character and Monster from Battlefield.TILE_SIZE
  * Move positioning of charaters and monsters from CombatInit to Battlefield
  * move Battler.get_battlefield_position() to Battlefield