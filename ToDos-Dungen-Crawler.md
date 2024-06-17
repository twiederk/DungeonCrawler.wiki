# Requirements
## Business
* Add movement to monsters



## Technical
* Fix unit tests
* Replace MonsterResource with CreatureResource
* Use CreatureResources also for Characters
  * Replace dictionary of PlayerStats
* Use CreatureResource to create characters and monsters in CombatInit



# To-Dos
* Add movement to monsters
  * find nearest character
  * Implemente bfs to find shortest path
    * stop criteria: target reached or no more movement
  * move monster along the path (slowly)
* Improve test: test_combat.test_get_battlefield
* Check if monster is next to character if yes attack, if not move. Check again at end of movement if monster is next to player if yes attack


# Know-How



# Ideas
