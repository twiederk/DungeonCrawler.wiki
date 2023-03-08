# World
* Add first adventure (bring something from the Kobold cave to Lord of Hirschhorn)
* Tileset is to dark (black background)
  * water with light blue
  * land with light green
* Hills on south coast of river are missing right tiles
* Add boat to cross river
## Hirschhorn castle
  * Game should start in hall of Hirschhorn castle
  * Fix walk through castle walls
  * Replace swarmp around castle with grass and hills
  * Add throne room with Lord of Hirschhorn (quests)
  * Add stable with horses
  * Add priest (healing)
  * Add hunter
  * Add dwarf (master of coin)
  * Add 2nd floor with room of Linda and Leon
  * Add cellar with dungeon (use dungeon of "Das Amulett von Hirschhorn")
## Hirschhorn village
  * get weapons and armor
## Kobold cave
  * Add chest
  * Set camera limits


# Combat
* Add attack to monsters
* Add movement to monsters
* Display when character hit (red circle abour monster)
* Display when character missed (yellow circle above monster)
* Display damage done by character
* Add idle animation to all monsters
* Add idle animation to characters
* Support different combat grounds (grass, hill, dungeon)


# Game
* Add transparent background to avatar
* Fog of war
  * Left tiles can be displayed in gray
* Light source can have different radius and duration
* Play sound when player moves
* Add a weapon to which does more damage
* Add experience points and level advancement 


# Technical
* Create one single Autoload named GameStats, which combines all Autoloads
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Remove getter and setter from Creature
* Remove GameInit.create_items(), Item scene and script?
* Rename LevelStats to MapStats
* Remove load and save from LevelStats
* Remove error messages in test_Combat.test_process_combat_state_done(): ERROR: Parameter "p_child" is null.
* Refactor or remove test in test_Combat, test_CombatInit and test_GameSystem
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder
