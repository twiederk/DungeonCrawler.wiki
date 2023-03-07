# Requirements
## Business
* Add encounters to kobold cave
* Add different monsters to encounters
* Use 32x32px in combat or scale = Vector2(2, 2)



## Technical
* Fog of war: Clear cells only when avatar moves not every _process_physics call (Avatar can emit a signal when moving)
* Remove getter and setter from Creature
* Replace MonsterManual with MonsterResource
* Encounter contains array of MonsterResources which is passed to Combat and used by CombatInit.create_monsters



# To-Dos



# Know-How



# Ideas

