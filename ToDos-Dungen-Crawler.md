# Requirements
## Business
* [DONE] Add animation to healing spell (UF)
* [DONE] Display weapon of character who is on turn
* Dead character should displayed dead body in CharacterWidget
* Monster attack to fast. It is unclear which monster did the damage. (UF)
  * Add attack animation and send end_turn() after animation is finished



## Technical



# To-Dos
* Dead character should displayed dead body in CharacterWidget
  * Conntect CharacterWidget with Creature_stats.state_changed signal with CharacterWidget._on_creature_state_changed()
  * Connection is establised in CharacterScreen.ready() due to PlayerStats
  * How to change sprite from character_stats.texture to dead body texture?




# Know-How



# Ideas
* Create texture containig only tiles for characters from Ultima4SpriteSheet.png
  * Create SpriteFrames resource for Characters containing (default, attack, dead)


