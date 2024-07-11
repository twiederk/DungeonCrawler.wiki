# Story
## Old mine quest
Skeletons have recently been spotted in the area around the old mine. They are making the area unsafe. The heroes have to determine where the skeletons come from. The skeletons are summoned by a necromancer in the old mine. The Necromancer used to live in the village of Hirschhorn. The heroes first have to gather information about the Necromancer so that they can enter the old mine. In the old mine they have to defeat the Necromancer.
* The gate of the old mine is closed and the characters must get the key to the mine first.
* The characters must search through the room of Jakob in Hirschhorn village to get more information about his background story (maybe he is a powerful wizard, but his wife died by one of his experiements and he got insane about this)
## Island quest
In the wood is a lake with an island. On the island is a tower and skeleton. The heros must borrow a boat from a fisher living at the lake. With the boat they can cross the river and kill the skeletons and free the tower.


# User Feedback
* Explain controls at start of game (UF)
* Display effect when attacked missed (UF)
* Add boat to cross river (UF)
* After picking up sword: "Do have better ... now?" (UF)
* Gold coin icon: "What is this?" (UF)
* Where is Jakob? I don't know how to continue after talking with Pedro (UF)
* Add flood and dry-out to river (UF)
* Why do the people now have a black background? (UF)


# Combat
* Monster attack to fast. It is unclear which monster did the damage.
* Bug: If more than one item is dropped in the same place. The state PlayerStats.display_item_pickup_screen gets wrong. Maybe display items in one ItemPickupScreen then.
* Dead character should displayed dead body in CharacterWidget
* Dead character should be displayed as dead when Battle starts
* Monster may drop no item
* Create Battler scene and inherit Monster and Character from it
  * replace `const scene = preload` with `@export var`
* Display color Health Bar (see [color health bar](https://www.youtube.com/watch?v=h1HVNXPWB6w))
* Add healing spell
* Add animation to healing spell
* Display more information at BattleEndPanel (gained XP, killed monsters, received coins, ...)
* Add attack animation and send end_turn() after animation is finished
* Display name of battler who is on turn
* Add real D&D values to characters and monsters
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
* Support different battlefields (grass, hill, dungeon)
* Display combat options as buttons, so they can be selected with keyboard and mouse. The keys for the shortcut is written in bold.
* Display output text in window in game. This window can be shown or hidden.
* Add critical hit
* Add fumble
* When player loses the combat he loses the game and the Start menu should be displayed


# Game
* Create weapon resources out of DnD5 spread sheet
* Create armor resources out of DnD5 spread sheet
* Create good resources out of DnD5 spread sheet
* Allow to set speed of monster movement animation
* Characters should always have the ability to end timeline by selecting "Gehabt euch wohl"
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
* Release game on steam


# World
* Bug: Avatar can move while ItemPickupScreen is displayed
* Bug: Continue button on ItemPickupScreen can lose focus, maybe just close item pickup screen by pressing space
* Animate environment (water, fountain)
* Buy or create tileset and replace Ultima tileset
* Tileset is to dark (black background)
  * water with light blue
  * land with light green
## Hirschhorn castle
  * Count of Hirschhorn should give characters gold so they could buy armor and weapon and other equipment
  * Count of Hirschhorn should reward characters when quest of old mine is solved
  * Party should get XPs after solving the old mine quest
  * Add stable with horses
  * Add priest (healing)
  * Add hunter
  * Add dwarf (master of coin)
  * Add 2nd floor with room of Linda and Leon
  * Add cellar with dungeon (use dungeon of "Das Amulett von Hirschhorn")
## Hirschhorn village
  * get weapons and armor
  * Position Avatar according to to the side he entered Hirschhorn village


# Technical
* Added loot table class, which replaces loot table files
* Replace ItemData autoload with propery dynamically filled dictionary of items (weapons, armor, goods)
* Remove name and health bar from Character
* Add signal max_hit_points changed to CreatureStats and connect it to CharacterWidget
* Update GUT
* private variables and functions names should start with an underscore (_)
* PlayerStats.character_stats should be private (_character_stats)
* Remove character_positions and monsters_positions from Battlefield use characters and monsters of Battle instead
* Remove GameInit.create_items(), Item scene and script?
* Remove all debugger warnings during test execution
* Battlefield.TILE_SIZE should only be used in Battlefield script
  * Remove dependencies from Battler, Character and Monster from Battlefield.TILE_SIZE
  * move Battler.get_battlefield_position() to Battlefield
* Analyse why it takes long to close the game
* Location scene: property scene name should be of type PackedScene
* Use stable version Dialogic 2.0
* Create MonsterManual based on spread sheets (see start of [Inventory System and Loot Table](https://www.youtube.com/watch?v=lZy_tVcJhm4))
* Create Items based on spread sheets (see start of [Inventory System and Loot Table](https://www.youtube.com/watch?v=lZy_tVcJhm4))

