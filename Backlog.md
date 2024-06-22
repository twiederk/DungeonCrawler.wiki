* Combat
  * Leon should start the battle (UF)
  * Monsters are to far away (UF)
    * Create algorithm to place monsters in combat
    * Create algorithm to place characters in combat
  * Display when character has died (UF)
  * send end turn command only after the monster has moved (check await command)
* Hirschhorn castle
  * Characters can walk over guards (UF)
  * Fix typo: Prinzessen -> Prinzessin, beordert -> gerufen (UF)
* World
  * I want to keep the button pressed to move (UF)
  

  


# Combat
* Add real D&D values to characters and monsters
* Bug: Monster is not attacking when it reaches character after movement
* Bug: Monster doesn't show TurnIndicator
* CreatureStats of characters must be retained after battle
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
* Display effect when attacked missed (UF)
* Support different battlefields (grass, hill, dungeon)
* Display combat options as buttons, so they can be selected with keyboard and mouse. The keys for the shortcut is written in bold.
* Display output text in window in game. This window can be shown or hidden.
* Add critical hit
* Add fumble
* Improve display of HealthBar, Name and TurnIndicator of Character, so they do not overlap
* When player loses the combat he loses the game and the Start menu should be displayed


# Game
* Party gets XPs from Graf of Hirschhorn after solving the old mine quest
* Add translation to game
* Try other shortcut for talk (Enter key)
* Remove History button of dialogic
* Add GameStartUI
  * Add Start game button
  * Add Load game button
  * Display title image
  * Display title
  * Display version number in start menu and remove it from world
* Add GamePauseUI
* Add GameOverUI
* Add save and load game
* Fog of war
  * Left tiles can be displayed in gray
* Light source can have different radius and duration
* Play sound when player moves
* Add a weapon to which does more damage
* Add experience points and level advancement 

# Story
Skeletons have recently been spotted in the area around the old mine. They are making the area unsafe. The heroes have to determine where the skeletons come from. The skeletons are summoned by a necromancer in the old mine. The Necromancer used to live in the village of Hirschhorn. The heroes first have to gather information about the Necromancer so that they can enter the old mine. In the old mine they have to defeat the Necromancer.



# World
* Check camera limits of all villages
* Buy or create tileset and replace Ultima tileset
* Create list of required tiles and sprites
* Tileset is to dark (black background)
  * water with light blue
  * land with light green
* Add boat to cross river
## Hirschhorn castle
  * Add stable with horses
  * Add priest (healing)
  * Add hunter
  * Add dwarf (master of coin)
  * Add 2nd floor with room of Linda and Leon
  * Add cellar with dungeon (use dungeon of "Das Amulett von Hirschhorn")
  * Count of Hirschhorn should reward characters when quest of old mine is solved
## Hirschhorn village
  * Bartender needs larger TalkDetectionZone
  * Healer should heal characters (UF)
  * Avatar always appears on bridge after leaving Hirschhorn village and can't get to castle then
  * get weapons and armor
  * Bug: The Avatar can leave the map to the right of the village
## Kobold cave
  * Add chest


# Technical
* Remove all debugger warnings during test execution
* Remove GameInit.create_items(), Item scene and script?
* Remove all single sprites (Encounter, Person) and use sprite sheet instead
* Use stable version Dialogic 2.0
* Battlefield.TILE_SIZE should only be used in Battlefield script
  * Remove dependencies from Battler, Character and Monster from Battlefield.TILE_SIZE
  * move Battler.get_battlefield_position() to Battlefield
* Combat should be startable as single scene (F6)
