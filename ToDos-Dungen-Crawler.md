# Requirements
## Business
* Hirschhorn castle
  * [DONE] Characters can walk over guards (UF)
  * [DONE] Fix typo: Prinzessen -> Prinzessin, beordert -> gerufen (UF)
* Combat
  * [DONE] Leon should start the battle (UF)
  * [DONE] Monsters are to far away (UF)
    * [DONE] Create algorithm to place monsters in battle
    * [DONE] Create algorithm to place characters in battle
  * [DONE] Display dead body when character has died (UF)
  * [DONE] Send end turn command only after the monster has moved (check await command)


## Technical



# To-Dos
* Fix unit test
  * test_Battle: nil
  * test_Battlefield: nil
  * test_BattleInit: nil
  * test_Battler: assertion error
  * test_Charactrr: assertion error




# Know-How



# Ideas
* Combat
  * Remove character_positions and monsters_positions from Battlefield use characters and monsters of Battle instead
  * Hide facing direction (red square) when charater is dead
  * Add attack animation and send end_turn() after animation is finished
  * Display name of battler who is on turn
* World
  * Move Avatar with pressed movement buttons (UF)
