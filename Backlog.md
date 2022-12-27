* Render dungeon out of Int grid
  * Store dungeon with walls
    * 0001 = North wall
    * 0010 = East wall
    * 0100 = South wall
    * 1000 = West wall
    * Other bit of Int could store other textures like doors. Example: 0010 1101 => Room with east door
    * each field store its own wall, due to this walls are stored double, but this also allows wall which can only be passed in one direction
    * The Int is the id for the required tile
* Add Player Two
* Add monster (golem) to dungeon
* Add attack to character
* Implement hand-to-hand fight between character and monster
* Allow fight between Linda & Leon against golem
* Add screenshot to ReadMe.md or wiki
* Create squares with Dungeondraft which contains rooms and corridors like in Karak
* Use best practice structrue of nodes: Main, World, GUI

