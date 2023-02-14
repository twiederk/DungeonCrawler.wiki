# User Features
* Get treasure when monster is killed (UF)
* Replace Goblins with bat (UF)


# Features
* Create WorldMapScene using ultima 4 tileset ([Game File Hacking](https://jtauber.github.io/game-hacking/ultima4_pc/#shapes))
* Search: `ultima 4 tileset`
* Use movement using RayTracing Node (see [Godot 3.0: Inheritance](https://www.youtube.com/watch?v=Z0w9Jviq57c&t=951s))
* Migrate to Godot 4
* Restart game
* Share on discord
* Add more content (furniture) to dungeon (UF)
* Create Script Item extends Reference. ItemArea2D becomes Composite with reference to Item holding gold variable.
* frame_coords of items should be human readable like Item.GOLD, instead of Vector(2, 30)
* Create ItemCatalog to provide items like the MonsterDictionary
* Write down coding patterns in Godot
* Add a second item (material) with different number of gold
* Add a weapon to which does more damage
* Game should stop when level is completed
* Add idle animation to all monsters
* Add counting of movement steps of character
* Add turn handling. End turn of character after movement and action is performed and switch to next character
* Support different items (accessory, armor, boot, drops, food, glove, helmet, material, pill, potion, quest, ring, shield, skill, weapon)
* Add tests and refactor Game._ready() function
* Fix Idle animation
* Create Character manual/dictionary reading data from Resource class/text file
* Load monster for MonsterDictionary from Resource class/text file
* Load monster with positions from Resource class/text file
* Load dungeon from Resource class/text file
  * How to handle resources?
* Add idle animation to characters
* Maybe Game can be devided into Script of World and (new) Level.
  * World holds data and method about the whole game
  * Level holds data and methods belonging to each level
  * GameInit becomes LevelInit
* Show direction the player is facing
  * Play animation for different directions
* Implement hand-to-hand fight between character and monster
* Display damage done by character
* Handle dead creatures
* Publish release with every version. Add this point to DoD
* Allow fight between Linda & Leon against golem
* Add level 2
* Add fog of war
* Define features of MVP
* Draw Hero Quest playground with TileMap
* Add Belvador as Character
* Update image in README.md

# Get feedback
* Discord channels
* Kids

# Play adventure
* Create party of characters
* Equip characters with items
* Move around and explore dungeons
* Turn based combat

# Assets from Humble Bundles
* C:\Daten\projects\HumbleBundles\7soulsrpggraphics_dungeontileset.zip
* C:\Daten\projects\HumbleBundles\segel2dcharactersbundle.zip
* Check Assets from Humble Bundles for treasure and furniture (stairs)
  * Create overview of asset sets to show what they contain
