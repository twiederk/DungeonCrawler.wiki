# World
* Tileset is to dark (black background)
  * water with light blue
  * land with light green
* Game should start in hall of Hirschhorn castle
* Hirschhorn castle
  * Add throne room with Lord of Hirschhorn (quests)
  * Add stable with horses
  * Add priest (healing)
  * Add hunter
  * Add dwarf (master of coin)
  * Add 2nd floor with room of Linda and Leon
  * Add cellar with dungeon (use dungeon of "Das Amulett von Hirschhorn")
* Hirschhorn village
  * get weapons and armor
* Kobold cave
  * first adventure
  * first battle
* Add transparent background to avatar


# Dungeon
* Use 32x32px in combat or scale = Vector2(2, 2)
* Create dwarfen mine as dungeon containing encounters with monsters and treasure
* Add fog of war to dungoens 


# Combat
* Add attack to monsters
* Add movement to monsters
* Is it possible to use different window ratio in combat (Project Settings -> Display -> Window -> Viewport Width/Height)?
* Display hitbox as red rectangle
* Display name of character
* Add health bar to Character and Monster
* Improve hightlight shape in combat
* Display damage done by character
* Implement hand-to-hand fight between character and monster
* Allow fight between Linda & Leon against golem
* Add idle animation to all monsters
* Add idle animation to characters


# Game
* Play sound when player moves
* Add a weapon to which does more damage
* Add experience points and level advancement 


# Technical
* Rename LevelStats to MapStats
* Remove load and save from LevelStats
* Remove error messages in test_Combat.test_process_combat_state_done(): ERROR: Parameter "p_child" is null.
* Refactor or remove test in test_Combat, test_CombatInit and test_GameSystem
* Remove getter and setter from Creature
* Replace MonsterManual with MonsterResource
* Encounter contains array of MonsterResources which is passed to Combat and used by CombatInit.create_monsters
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder
* Write down coding patterns in Godot
