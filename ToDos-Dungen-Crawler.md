# Requirements
## Business
* [DONE] Add encounters to kobold cave
* [DONE] Use 32x32px in combat or scale = Vector2(2, 2)



## Technical
* [DONE] Encounter contains array of MonsterResources
* [DONE] Replace MonsterManual with MonsterResource
* [DONE] Remove const dungeon from Combat 
* [DONE] Fog of war: Clear cells only when avatar moves not every _process_physics call (Avatar can emit a signal when moving)



# To-Dos



# Know-How



# Ideas
* Bug: Fog of war is lost after encounter
* Create algorithm to place monsters in combat
* Create algorithm to place characters in combat
* Remove getter and setter from Creature
* Set camera limits for Kobold cave
* Create one single Autoload named GameStats, which combines all Autoloads
* Remove GameInit.create_items(), Item scene and script?