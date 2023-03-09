# World
* Increase size of city and dungeon maps that now background is visible to the user
* Add first adventure (bring something from the Kobold cave to Lord of Hirschhorn)
* Tileset is to dark (black background)
  * water with light blue
  * land with light green
* Add boat to cross river
## Hirschhorn castle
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


# Combat
* Add health bar to Character
* Add attack to monsters
* Add movement to monsters
* Display damage done by character
* Add idle animation to all monsters
* Add idle animation to characters
* Support different combat grounds (grass, hill, dungeon)


# Game
* Add save and load game
* Add transparent background to avatar
* Fog of war
  * Left tiles can be displayed in gray
* Light source can have different radius and duration
* Play sound when player moves
* Add a weapon to which does more damage
* Add experience points and level advancement 


# Technical
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Remove getter and setter from Creature
* Remove GameInit.create_items(), Item scene and script?
* Remove error messages in test_Combat.test_process_combat_state_done(): ERROR: Parameter "p_child" is null.
* Refactor or remove test in test_Combat, test_CombatInit and test_GameSystem
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder
