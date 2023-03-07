# Requirements
## Business
* Add encounters to kobold cave
* Use 32x32px in combat or scale = Vector2(2, 2)



## Technical
* [DONE] Encounter contains array of MonsterResources which is passed to Combat and used by CombatInit.create_monsters
* [DONE] Replace MonsterManual with MonsterResource
* Remove const dungeon from Combat 
* Fog of war: Clear cells only when avatar moves not every _process_physics call (Avatar can emit a signal when moving)



# To-Dos
* Remove const dungeon from Combat
  * move characters to player stats



# Know-How



# Ideas
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Remove getter and setter from Creature
* Create one single Autoload named GameStats, which combines all Autoloads
* Remove GameInit.create_items(), Item scene and script?