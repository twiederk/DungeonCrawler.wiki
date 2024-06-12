# World
* Tileset is to dark (black background)
  * water with light blue
  * land with light green
* Add boat to cross river
## Hirschhorn castle
  * Add throne room with Lord of Hirschhorn
  * Add stable with horses
  * Add priest (healing)
  * Add hunter
  * Add dwarf (master of coin)
  * Add 2nd floor with room of Linda and Leon
  * Add cellar with dungeon (use dungeon of "Das Amulett von Hirschhorn")
## Hirschhorn village
  * Bartender needs larger TalkDetectionZone
  * Avatar always appears on bridge after leaving Hirschhorn village and can't get to castle then
  * get weapons and armor
## Kobold cave
  * Add chest

# Combat
* Convert all sprites to 32x32
* Add health bar to Character
* Add attack to monsters
* Add movement to monsters
* Display damage done by character
* Add idle animation to all monsters
* Add idle animation to characters
* Support different combat grounds (grass, hill, dungeon)


# Game
* Try other shortcut for talk (Enter key)
* Remove History button of dialogic
* Add GameStartUI
* Add GamePauseUI
* Add GameOverUI
* Add save and load game
* Fog of war
  * Left tiles can be displayed in gray
* Light source can have different radius and duration
* Play sound when player moves
* Add a weapon to which does more damage
* Add experience points and level advancement 


# Technical
* Fix unit tests
* Use Node instead of RefCounted and attach them to scene (Inventory, GameSystem, Creature, CombatInit)
* Use stable version of dialogic 2.0
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Remove getter and setter from Creature
* Remove GameInit.create_items(), Item scene and script?
* Fix error messages in test_Combat.test_process_combat_state_done(): ERROR: Parameter "p_child" is null.
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder
