# Requirements
## Business
* [DONE] Add animation to healing spell (UF)
* [DONE] Display weapon of character who is on turn
* [DONE] Dead character should displayed dead body in CharacterWidget



## Technical



# To-Dos




# Know-How



# Ideas
* Monster attack to fast. It is unclear which monster did the damage. (UF)
  * Add attack animation and send end_turn() after animation is finished
* Create sprite sheet called CreatureSpriteSheet containig sprites for character animation from Ultima4SpriteSheet.png
  * Each creature has its own row for animation sprites
  * Update sprite frames Fighter.tres and Mage.tres using this new sprite sheet (default, attack, dead)
* Support all DnD5e conditions with CreatureStats (see [Conditions](https://roll20.net/compendium/dnd5e/Conditions#content))


