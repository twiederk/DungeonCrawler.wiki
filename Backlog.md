
# User Feedback
* I want to by things with my gold (UF)
* There should be locked doors which must be opened with the proper key (UF)
* What is the name and damage of the weapon? (UF)
  * Display damage and name in InventoryScreen or add popup display
* Add music to the game. Different music for different places (UF)
* Taking a drink should also heal some hit points (UF)
* I want to play it with the controller (UF)
* Graphic hurts my eyes (UF)
  * Replace black background in all tiles with color
  * Recolor tile for ground of castle
* Display effect when attacked missed (UF)
* Add boat to cross river (UF)
* Where is Jakob? I don't know how to continue after talking with Pedro (UF)
  * I need a hint. Where to go (place) or who to ask (person). (UF)
* Add flood and dry-out to river (UF)
* Why do the people now have a black background? (UF)
* How long does the message stay in the MessageScreen (UF)


# Battle
* Use hexagon battlefield
* Add sling as ranged weapon
* Remove ranged weapons from Linda and Leon an put them in the armory of Hirschhorn Castle
* How to use Hurtbox of Battler to handle attacks and damage?
  * Display AreaOfEffect (Hitbox) always during the turn of the battler
  * All battlers in the AreaOfEffect (Hurtbox) are selectable targets
  * Battlers which are selectable targets, can highlight themselves
* Replace MeleeTargetSelection with RangedTagetSelection of range 1
* Add skeleton with ranged weapon
* Improve attack animation of Leon and skeleton
* Replace BFS with A-Star algorithm
* Play sound when player moves
* Remove dependency from CharacterBattler to Battlefield.TILE_SIZE
* Battler._on_animation_finished seems odd. Can it be removed or at least renamed to _on_attack_animation_finished?
* Can RayCasts be removed from MonsterBattler or CharacterBattler or even Battler?
* Selection of targets could be better with the arrow keys. Sort targets by distance to character
* Shooting in hand-to-hand is forbidden or the hit is randomly distributed between the battlers involved in the hand-to-hand combat
* Shooting while in hand-to-hand is impossible
* Display different projectiles for different weapons and spells
* projectiles should have different velocity for different weapons
* attack animation should be played when player shoots with ranged weapon
* Monsters can drop up to 4 items which can be placed in the tile on the battlefield where the monster was killed
* Added loot table class, which replaces loot table files
* Monster may drop no item
* Display color Health Bar (see [color health bar](https://www.youtube.com/watch?v=h1HVNXPWB6w))
* Add defend action
* Add healing spell
* Add spell "Summon Skeletons" to Skeleton chief 
* Display more information at BattleEndPanel (gained XP, killed monsters, received coins, ...)
* Add real D&D values to characters and monsters
* Improve turn indicator (improve graphic, render in green for characters, render in red for monsters, blink)
* Sort battlers by initative (see all_battlers.sort_custom(_sort_turn_order_ascending))
* Support different battlefields (grass, hill, dungeon)
* Display combat options as buttons, so they can be selected with keyboard and mouse. The keys for the shortcut is written in bold.
* Add critical hit
* Add fumble
* When player loses the combat he loses the game and the Start menu should be displayed
* Create separate BattlefieldTileSet containing only necessary tiles, instead of whole Ultima5TileSet
* Remove name and health bar from Character


# MessageScreen
* Bug: MessageScreen.gd(30): The method remove_line(0) does not exist
* Display information in different colors in MessageScreen


# InventoryScreen
* Add corner radius to InventoryScreen
* Add keyboard support to equip and swap items


# HelpScreen
* Add tab to HelpScreen with title "Kampf" and display key controls for battle
* Add different categoryies for Battle, Worldmap, Layout (display of different screens)


## StartMenu
* The title image is to realisic it should be more like PixelArt


# Game
* Display an image of the location when changing the scene to it
* Display available key shortcuts in bottom row of screen
* Support all DnD5e conditions with CreatureStats (see [Conditions](https://roll20.net/compendium/dnd5e/Conditions#content))
* Add attributes to game (str, dex, con, int, wis, cha)
* Loot can be created out of inventory of monster
* Create good resources out of DnD5 spread sheet
* Create manual resources out of DnD4 spread sheet and replace Skeleton.tres and SkeletonChief.tres
* Allow to set speed of monster movement animation
* Characters should always have the ability to end timeline by selecting "Gehabt euch wohl"
* Add translation to game
* Try other shortcut for talk (Enter key)
* Remove History button of dialogic
* Add GameStartUI
  * Add Load game button
* Add GamePauseUI
* Add GameOverUI
* Add save and load game
* Fog of war
  * Left tiles can be displayed in gray
* Light source can have different radius and duration
* Add experience points and level advancement
* Release game on steam


# World
* Way to armoury is blocked by door or guard until party talks to lord of Hirschhorn
* Animate environment (water, fountain)
* Buy or create tileset and replace Ultima tileset
* Tileset is to dark (black background)
  * water with light blue
  * land with light green

## Hirschhorn castle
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
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Draw class and sequence diagram with excalidraw
* Remove variable PlayerStats.monster_resources. It is only used for current loot table solution
* Implement separate Sound class to play audio files in game
* replace `const scene = preload` with `@export var`
* Check for Law of Demeter violations and use it to identify missing objects
* PlayerStats.character_stats should be private (_character_stats)
* CreatureStats should be replaced by CharacterSheet. Which contains all necessary information, like attributes, appearance, inventory etc.
  * Analyse CharacterSheet class of d20framework!!!
* Analyse why it takes long to close the game
* Location scene: property scene name should be of type PackedScene
* Use stable version Dialogic 2.0

