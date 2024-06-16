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
* Create grid out of tilemap, characters and monsters
* print grid to console
* find_target_position
  * find nearest character
  * find nearest free attack position to character
    * How is the order of nearest free attack position?
  * Evaluate proper BFS algorithm (Dijstra, BFS, AStar)
    * Use BFS to find shortest path
    * stop criteria: target reached or no more movement
  * move monster along the path (slowly)


# Know-How



# Ideas
