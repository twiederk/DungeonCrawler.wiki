# Requirements
## Business
* Add encounters to kobold cave
* Use 32x32px in combat or scale = Vector2(2, 2)



## Technical
* Encounter contains array of MonsterResources which is passed to Combat and used by CombatInit.create_monsters
* Fog of war: Clear cells only when avatar moves not every _process_physics call (Avatar can emit a signal when moving)
* Remove getter and setter from Creature
* [DONE] Replace MonsterManual with MonsterResource



# To-Dos
* Combat creates monsters from EncounterStats


# Know-How



# Ideas

