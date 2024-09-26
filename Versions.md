# Version 1.43.0 (26.09.2024)
* Added skeleton with ranged weapon
* Added KeyControlScreen displaying context-sensitive key controls
* Cleaned up structure of assets

# Version 1.42.0 (24.09.2024)
* Added spell casting
* Added jump to start menu when player lost battle
* Replaced MeleeTargetSelection with RangedTagetSelection of range 1


# Version 1.41.0 (22.09.2024)
* Added range to weapons
* Added display of weapon range
* Added start menu


# Version 1.40.0 (20.09.2024)
* Added monster with ranged weapon
* Added area of effect to MeleeTargetSelection
* Added unlimited movement for characters when all monsters are killed
* Added grid to battlefield


# Version 1.39.0 (19.09.2024)
* Added display of movement points
* Added key shortcut to end battle
* Added start in fullscreen exclusive mode


# Version 1.38.0 (18.09.2024)
* Added ranged weapons to characters


# Version 1.37.0 (15.09.2024)
* Added MonsterScreen to battle


# Version 1.36.0 (30.08.2024)
* Bug Fix: Character image wasn't displayed properly in InventoryScreen
* Replaced TileMap node with TileMapLayer node


# Version 1.35.0 (27.08.2024)
* Added 32-pixel graphics to battle
* Upgrade to Godot 4.3


# Version 1.34.0 (16.08.2024)
* Added HelpScreen
* Bug fix: Fixed removing equipd weapon and armor from character


# Version 1.33.0 (11.08.2024)
* Added passing of items between characters
* Added armor and weapons for Linda and Leon in Hirschhorn Castle


# Version 1.32.0 (06.08.2024)
* Added ArmorSlot to InventoryScreen
* Created armor resources out of DnD5 spread sheet


# Version 1.31.0 (02.08.2024)
* Refactored Map, Battler and Slot to use inherited scenes
* Display damage of weapon in inventory screen


# Version 1.30.0 (27.07.2024)
* Added InventoryScreen


# Version 1.28.0 (19.07.2024)
* Added MessageScroll to display information to player
* Updated attack animation of Fighter and Mage


# Version 1.27.0 (18.07.2024)
* Added attack animation
* Bug fix: WeaponData.txt wasn't exported


# Version 1.26.0 (16.07.2024)
* Added animation for healing spell to CharacterWidget
* Added display weapon of character who is on turn to CharacterWidget
* Added display of dead character to CharacterWidget


# Version 1.25.0 (14.07.2024)
* Added display of dead character at start of battle
* Added database to store weapons


# Version 1.24.0 (12.07.2024)
* Add damage based on weapon of character


# Version 1.23.1 (11.07.2024)
* Bug Fix: No items are dropped in exported game


# Version 1.23.0 (10.07.2024)
* Added loot table


# Version 1.22.0 (08.07.2024)
* Display characters stats
* Display damage done by battler


# Version 1.21.0 (07.07.2024)
* Added items to Old Mine
* Bug Fix: Old Mine quest was solved by just leaving the Old Mine


# Version 1.20.0 (30.06.2024)
* Added BattleEndPanel
* Added healing of party at Hirschhorn village


# Version 1.19.0 (28.06.2024)
* Added animation to persons you can talk to
* Added more story line


# Version 1.18.0 (28.06.2024)
* Added timeline to framer in Hirschhorn village
* Removed sound when text is displayed with Dialogic
* Bug Fix: Talk to persons didn't start


# Version 1.17.0 (28.06.2024)
* Added Avatar movement with pressed keys
* Bug Fix: Avatar bound to map
* Bug Fix: Camera shows only map


# Version 1.16.0 (25.06.2024)
* Leon starts first in battle
* Created Battlefield scene and added it to Battle. Implemented placement of battlers using markers of Battlefield scene
* Display dead character body
* Implemented movement with movement timer


# Version 1.15.0 (21.06.2024)
* Add throne room with Lord of Hirschhorn to Hirschhorn castle
* Display intro when game starts at Hirschhorn castle
* Display game version in lower left corner
* Rename Combat, CombatInit to Battle, BattleInit


# Version 1.14.0 (21.06.2024)
* Added Old Mine quest
* Refactored CombatInit to use CreatureResources for Monsters and Characters


# Version 1.13.0 (19.06.2024)
* Added movement to monsters
* Fixed unit tests


# Version 1.12.0 (16.06.2024)
* Added health bar to Character
* Added attack to monsters


# Version 1.11.0 (15.06.2024)
* Added idle animation to monsters and characters
* Added monsters to Combat
* Refactored handling combat by replacing process function with handling by signals
* Refactored inheritance by turning Creature into CreatureStats and create new base class Battler for Character and Monster
* Replaced Combat.highlight with Battler.turn_indicator


# Version 1.10.0 (12.06.2024)
* Added Goldhausen Village
* Updated to Godot 4.2
* Updated to GUT 9.2.1


# Version 1.9.0 (12.03.2023)
* Added map of Hirschhorn village
* Changed shortcut for talk from T to R


# Version 1.8.0 (09.03.2023)
* Added Dialogic
* Added quest to Lord of Hirschhorn
* Added TalkDetectionZone to Person Updated GUT


# Version 1.7.0 (09.03.2023)
* Added Lord of Hirschhorn
* Improved maps of Hirschhorn castle and Kobold cave
* Fixed all tests


# Version 1.6.0 (09.03.2023)
* Added collision to castle walls
* Added camera limits
* Added HitEffect
* Placed game start in castle Hirschhorn


# Version 1.5.0 (08.03.2023)
* Added name to Character scene
* Added health bar to monsters
* Added display of CharacterHitbox as red square
* Fixed bug of lost cleared fog cells


# Version 1.4.0 (07.03.2023)
* Added array of MonsterResources to encounter
* Added encounters to kobold cave
* Replaced MonsterManual with MonsterResource
* Added scale = Vector2(2, 2) to combat scene and use 16px steps
* Fixed fog of war to clear tiles only when avatar moved


# Version 1.3.0 (07.03.2023)
* Added tunnels and rooms to kobold cave
* Added fog of war to kobold cave


# Version 1.2.0 (03.03.2023)
* Updated in README.md
* Added remove of defeated encounter from map
* Added counting of movement steps of character
* Added turn handling. End turn of character after action is performed and switch to next character


# Version 1.1.0 (01.03.2023)
* Added end combat when last monster dies
* Added application icon Removed Ultima resources


# Version 1.0.0 (28.02.2023)
* Added sprites from Ultima to combat
* Refactored movement of charater from move_and_collide to Ray_Cast


# Version 0.19.0 (27.02.2023)
Added Encounter scene to enter combat


# Version 0.18.0 (26.02.2023)
* Added entering of locations
* Added Hirschhorn castle
* Added Kobold cave


# Version 0.17.0 (26.02.2023)
* Added Neckartal map


# Version 0.16.0 (24.02.2023)
* Migrated to Godot 4


# Version 0.15.0 (21.02.2023)
* Added player to world map


# Version 0.14.0 (20.02.2023)
* Added Ultima scene and script to load towns and world of Ultima IV


# Version 0.13.0 (10.02.2023)
*  Moved all resources to Assets directory


# Version 0.12.0 (06.01.2023)
* Added level complete with HUD
* Added dungeon dictionary
* Restructured and renamed scenes, scripts and assets


# Version 0.11.0 (05.01.2023)
* Added HighlightSape
* Added Inventory and Item
* Added pick up of gold


# Version 0.10.0 (03.01.2023)
* Added more monsters to the dungeon
* Added MonsterDictionary
* Added improved animations for knights
* Removed orphans in tests


# Version 0.9.0 (02.01.2023)
* Added attack animation to Character
* Added hurt sound to Monster
* Added 2nd monster to dungeon


# Version 0.8.0 (01.01.2023)
* Add rules for attack (name, hit points, armor class, damage)


# Version 0.7.0 (30.12.2022)
* Added attack by pressing space
* Added limits to the camera
* Removed Background and MapRenderer scene


# Version 0.6.0 (29.12.2022)
* Added character moving turn by turn
* Added camera points at moving character
* Added README.md


# Version 0.5.0 (28.12.2022)
* Added EarthTileSet with collision
* Removed background and MapRenderer


# Version 0.4.0 (27.12.2022)
* Added MapRenderer to load dungeon from text file.
* Added best practice structure of nodes: Main, World, GUI


# Version 0.3.0 (10.09.2022)
* Added collision between character and dungeon walls


# Version 0.2.0 (09.09.2022)
* Added knight to dungeon
* Added GUT to use TDD


# Version 0.1.0 (09.09.2022)
* Added dungeon floor
