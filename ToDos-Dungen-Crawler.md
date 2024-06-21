# Requirements
## Business
* Add throne room with Lord of Hirschhorn to Hirschhorn castle
* Display intro when game starts at Hirschhorn castle
  * "_Ihr seid Prinzessen Linda und Ritter Leon im Dienste des Grafen von Hirschhorn. Der Graf hat euch in seinen Thronsaal beordert, um euch einen Auftrag zu erteilen._"
* Display game version in lower left corner



## Technical
* Rename Combat, CombatInit to Battle, BattleInit
* Rename EncounterStats to BattleStats or can the required stats passed, maybe via constructor?
* Find solution for relationship of Combat and Battlefield
  * Combat.get_battlefield() always creates a new battlefield
  * Combat._ready() call Battlefield.new().place_characters and Battlefield.new().place_monsters
* Learn to use variable Autoload variables and functions in dialogic



# To-Dos



# Know-How



# Ideas
