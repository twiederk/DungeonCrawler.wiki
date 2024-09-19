# Requirements
## Business
* [DONE] Game should start in fullscreen exclusive mode
* [DONE] Display of version is missing
* [DONE] Selecting a target should be done with the A-key instead of space-key (UF)
* [DONE] Add key to end battle when all enemies are killed
* Display number of movement points


## Technical
* [DONE] Removed Battler.get_battlefield_position()
* [DONE] Get rid of Battlefield.character_positions and Battlefield.monster_positions
* [DONE] Battler gets Battlefield on its creation not as parameter with each Battler.start_turn() call
* [DONE] Suppress debugger warnings where necessary



# To-Dos
* Connect CreatureStats.movement signals with movement bar
* No need to rotate health bar
* place MovementBar in MonsterWidget properly
* Try to display MovementBat, that it reduces with every step
* Display MovementBar only in battle




# Know-How



# Ideas
* Linda needs spells to cast (UF)
  * Add cast a spell action
* Add spells to character
  * Check solution in d20framework
  * draw class and sequence diagram
* Create spell Magic Missile
  * create table in ms access database
  * implement proper csv file importer
* CharacterWidget should display spell 
* Character should be able to select his spell out of a list of spells.
* Workflow 1
  * Player opens SpellScreen: This can be done by pressing F1 for Leon or F2 for Linda like InventoryScreen
  * Player opens SpellScreen: This is a tab in the InventoryScreen. Then InventoryScreen would become a CharacterScreen with tabs for different sections of the character
  * Player can select spell using drag an drop to assign it as attack like it is done with the weapon
  * Spell is cast by pressing A like a weapon. In case of Magic Missile it is a RangedTargetSelection.
* Workflow 2
  * Spell is cast by pressing Z for zaubern
  * list of attack spells is shown
  * player selects spell to cast
