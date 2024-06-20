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
  * Replace MonsterResource with CreatureResource
  * Replace dictionary of PlayerStats
  * Use CreatureResource to create characters and monsters in CombatInit
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script
* Restructure tests
  * use only on directory for all tests
  * Tests, which instanciate a scene get the suffix Scene



# To-Dos
* exported project to create release artifact
* Remove unused font




# Know-How



# Ideas
* Rename Combat to Battle
* Battlefield.TILE_SIZE should only be used in Battlefield script
  * Remove dependencies from Battler, Character and Monster from Battlefield.TILE_SIZE
  * Move positioning of charaters and monsters from CombatInit to Battlefield
  * move Battler.get_battlefield_position() to Battlefield