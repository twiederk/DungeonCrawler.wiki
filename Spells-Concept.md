# Concept
* Add spells to character (CreatureStatus)
  * Check solution in d20framework
  * draw class and sequence diagram
* Create spell Magic Missile
  * create table in ms access database
  * implement proper csv file importer
* CharacterWidget should display spell 
* Character should be able to select his spell out of a list of spells.

# Click-Through Behavior
## Workflow 1
  * Player opens SpellScreen: This can be done by pressing F1 for Leon or F2 for Linda like InventoryScreen
  * Player opens SpellScreen: This is a tab in the InventoryScreen. Then InventoryScreen would become a CharacterScreen with tabs for different sections of the character
  * Player can select spell using drag an drop to assign it as attack like it is done with the weapon
  * Spell is cast by pressing A like a weapon. In case of Magic Missile it is a RangedTargetSelection.
## Workflow 2
  * Spell is cast by pressing Z for zaubern
  * list of attack spells is shown
  * player selects spell to cast