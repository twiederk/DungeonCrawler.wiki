# Requirements
## Business
* Implement hand-to-hand fight between character and monster
* Add rules for attack (attack, armor class, damage, hit points, etc)
* Share on discord channel



## Technical
* [DONE] Design inheritance of creature, character and monster scenes



# To-Dos
* Move attack to GameSystem (DnD5e)
 * Implement tests for GameSystem.attack
  * creature must be attacked by current active creature
* Refactor filling of creature in GameLogic.create_characters/create_character
  * Improve tests for GameLogic.create_characters/create_character
* Remove orphans from tests
* Check commits for strange/unnecessary changes



# Know-How
* [GUT: Butch Teaches Typing](https://www.youtube.com/@butchteachestyping6796)



# Ideas
* Give characters names
* Play animation if attack misses
* Play animation if attack hits
* Play animation for attack
* Play animation for different directions
* Provide textures in 32x32px
* Handle dead creatures in creatures list
