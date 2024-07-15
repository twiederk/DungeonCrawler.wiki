# Requirements
## Business
* [DONE] Add animation to healing spell (UF)
* Monster attack to fast. It is unclear which monster did the damage. (UF)
  * Add attack animation and send end_turn() after animation is finished
* Display weapon of character who is on turn
* Dead character should displayed dead body in CharacterWidget



## Technical
* Display weapon of character who is on turn
  * Conntect CharacterWidget with Battler.turn_started and end_Battler.turn_ended signal with CharacterWidget._on_focus() and _on_unfocus()
  * Connection must be done in Battle.ready()
* Dead character should displayed dead body in CharacterWidget
  * Conntect CharacterWidget with Creature_stats.state_changed signal with CharacterWidget._on_creature_state_changed()
  * Connection is establised in CharacterScreen.ready() due to PlayerStats
  * How to change sprite from character_stats.texture to dead body texture?



# To-Dos




# Know-How



# Ideas


