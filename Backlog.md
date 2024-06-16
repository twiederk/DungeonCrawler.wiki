# World
* Buy or create tileset and replace Ultima tileset
* Create list of required tiles and sprites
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
* Combat should be startable as single scene (F6)
* Use readable font for text in combat (see bradley video)
  * What are the display/window settings in the game of bradley?
* Replace MonsterResource with CreatureResource
* Use Creature Resources also for Characters
* Use CreatureResource to create characters and monsters in CombatInit
* Add movement to monsters
* Add skip turn
* Add cast a spell
* Display number of movement points
* Turn indicator
  * render behind current battler
  * render in front of a other battlers
  * render in green for characters
  * render in red for monsters
  * blink
* Sort battlers by initative (see all_battlers.sort_custom(_sort_turn_order_ascending))
* Display damage done by battler
* Display effect when attacked missed
* Support different combat grounds (grass, hill, dungeon)
* Display combat options as buttons, so they can be selected with keyboard and mouse. The keys for the shortcut is written in bold.
* Display output text in window in game. This window can be shown or hidden.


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
* Add critical hit
* Add fumble


# Technical
* Fix unit tests
* Use stable version of dialogic 2.0
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Remove getter and setter from Creature
* Remove GameInit.create_items(), Item scene and script?
* Fix error messages in test_Combat.test_process_combat_state_done(): ERROR: Parameter "p_child" is null.
* Remove all single sprites (Encounter, Person) and use sprite sheet instead
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
* Can Monster store MonsterResource directly? To avoid copying of each value from MonsterResource to Creature
  * Maybe create Scene for each Monster (Skeleton) and reuse Monster script