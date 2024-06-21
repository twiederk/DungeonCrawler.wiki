# Combat
* Rename Combat to Battle
* Rename EncounterStats to BattleStats
* Battlefield.TILE_SIZE should only be used in Battlefield script
  * Remove dependencies from Battler, Character and Monster from Battlefield.TILE_SIZE
  * Move positioning of charaters and monsters from CombatInit to Battlefield
  * move Battler.get_battlefield_position() to Battlefield
* Find solution for relationship of Combat and Battlefield
  * Combat.get_battlefield() always creates a new battlefield
  * Combat._ready() call Battlefield.new().place_characters and Battlefield.new().place_monsters
* Bug: Monster is not attacking when it reaches character after movement
* Bug: Monster doesn't show TurnIndicator
* Improve display of HealthBar, Name and TurnIndicator of Character, so they do not overlap
* Combat should be startable as single scene (F6)
* Add skip turn
* Add cast a spell
* Add spell "Summon Skeletons" to Skeleton chief 
* Display number of movement points
* Turn indicator
  * improve graphic
  * render behind current battler
  * render in front of a other battlers
  * render in green for characters
  * render in red for monsters
  * blink
* Sort battlers by initative (see all_battlers.sort_custom(_sort_turn_order_ascending))
* Display damage done by battler
* Display effect when attacked missed
* Support different battlefields (grass, hill, dungeon)
* Display combat options as buttons, so they can be selected with keyboard and mouse. The keys for the shortcut is written in bold.
* Display output text in window in game. This window can be shown or hidden.
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Add critical hit
* Add fumble


# Game
* Display intro when game starts at Hirschhorn castle
  * "_Ihr seid Prinzessen Linda und Ritter Leon im Dienste des Grafen von Hirschhorn. Der Graf hat euch in seinen Thronsaal beordert, um euch einen Auftrag zu erteilen._"
* Add translation to game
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


# Technical
* Display game version in lower left corner
* Remove all debugger warnings during test execution
* Remove GameInit.create_items(), Item scene and script?
* Remove all single sprites (Encounter, Person) and use sprite sheet instead
* Update dialogic
* Learn to use variable properly in dialogic
