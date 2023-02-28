* Refactor movement of charater from move_and_collide to Ray_Cast
* Remove defeated encounter from map and set PlayerStats.start_position accordingly
* Decide to use sprites from Ultima or from modern tileset


# World
* Hirschhorn castle
  * Add throne room with Lord of Hirschhorn (quests)
  * Add stable with horses
  * Add priest (healing)
  * Add hunter
  * Add dwarf (master of coin)
  * Add 2nd floor with room of Linda and Leon
  * Add cellar with dungeon
* Hirschhorn village
  * get weapons and armor
* Kobold cave
  * first adventure
  * first battle
* Add transparent background to avatar


# Dungeon
* Create dwarfen mine as dungeon containing encounters with monsters and treasure
* Add fog of war to dungoens 


# Combat
* Display damage done by character
* Show direction the player is facing
  * Play animation for different directions
* Add counting of movement steps of character
* Add turn handling. End turn of character after movement and action is performed and switch to next character
* Implement hand-to-hand fight between character and monster
* Allow fight between Linda & Leon against golem
* Handle dead creatures
* Add idle animation to all monsters
* Add idle animation to characters


# Game
* Save Ultima code by extrancting it to own project
* Remove unused resources
  * Battle
  * Ultima
* Add a weapon to which does more damage
* Add level 2
* Update image in README.md
* Write down coding patterns in Godot
