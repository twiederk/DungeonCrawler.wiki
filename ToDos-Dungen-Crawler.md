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
  * find_target_position
    * find nearest character
    * find nearest free attack position to character
      * How is the order of nearest free attack position?
    * Evaluate proper BFS algorithm (Dijstra, BFS, AStar)
      * Use BFS to find shortest path
      * stop criteria: target reached or no more movement
    * move monster along the path (slowly)
* Improve test: test_combat.test_get_battlefield


# Know-How



# Ideas
