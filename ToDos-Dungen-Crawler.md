# Requirements
## Business
* Complete quest with skeletons in old mine
  * Lord of Hirschhorn congrats player when skeleton chief is killed
  * Improve KoboldCaveMap
    * Layout
    * Encounters
  * Improve HirschhornCastleMap
    * Rooms and walls
* [DONE] Improve readability of text (see [bradley video](https://www.youtube.com/watch?v=LOhfqjmasi0&list=PLqd33NMgrBvOQYPTHoCEaJ0CjwnOvETaC&index=5&t=3643s))



## Technical
* [DONE] Move Combat.TILE_SIZE to Battlefield.TILE_SIZE
* [DONE] Use CreatureResources for Monsters and Characters
* [DONE] Restructure tests



# To-Dos



# Know-How



# Ideas
* Display intro when game starts at Hirschhorn castle
  * "_Ihr seid Prinzessen Linda und Ritter Leon im Dienste des Grafen von Hirschhorn. Der Graf hat euch in seinen Thronsaal beordert, um euch einen Auftrag zu erteilen._"
* Rename Combat to Battle
* Rename EncounterStats to BattleStats
* Battlefield.TILE_SIZE should only be used in Battlefield script
  * Remove dependencies from Battler, Character and Monster from Battlefield.TILE_SIZE
  * Move positioning of charaters and monsters from CombatInit to Battlefield
  * move Battler.get_battlefield_position() to Battlefield
* Find solution for relationship of Combat and Battlefield
  * Combat.get_battlefield() always creates a new battlefield
  * Combat._ready() call Battlefield.new().place_characters and Battlefield.new().place_monsters
* Add translation to game