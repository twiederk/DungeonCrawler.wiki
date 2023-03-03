# World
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
* Create dwarfen mine as dungeon containing encounters with monsters and treasure
* Add fog of war to dungoens 


# Combat
* Is it possible to use different window ratio in combat (Project Settings -> Display -> Window -> Viewport Width/Height)?
* Display name of character
* Add health bar to Character and Monster
* Improve hightlight shape in combat
* Display damage done by character
* Show direction the player is facing
  * Play animation for different directions
* Implement hand-to-hand fight between character and monster
* Allow fight between Linda & Leon against golem
* Handle dead creatures
* Add idle animation to all monsters
* Add idle animation to characters


# Game
* Add a weapon to which does more damage
* Add experience points and level advancement 


# Technical
* Refactor or remove test in test_Combat, test_CombatInit and test_GameSystem
* Remove getter and setter from Creature
* Replace MonsterManual with MonsterResource
* Encounter contains array of MonsterResources which is passed to Combat and used by CombatInit.create_monsters
* Extract Combat.characters, Combat.character, Combat.character_pointer and next_character to CombatOrder
  * Add monsters to CombatOrder
* Write down coding patterns in Godot
