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
* Manhattan distance
```
    fun manhattenDistance(other: Point2D): Int =
        abs(x - other.x) + abs(y - other.y)
```
* Find target position
  * all positions around characters which are free. Select the nearest.
* Test to find path from lower right corner to upper left target
* Monster.action
  * check if character is in attached field
     * if yes attack him and end turn
     * if not move to neareast character
       * animation of movement must be visible to player
     * check if character is in attached field now
       * if yes attack him and end turn
       * if not end turn
* Improve test: test_combat.test_get_battlefield


# Know-How



# Ideas
