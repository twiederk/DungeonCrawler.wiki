# Requirements
## Business
* Monster attack to fast. It is unclear which monster did the damage. (UF)
  * Add attack animation and send end_turn() after animation is finished
* [DONE] Bug: In exported game the CharacterWidget displays the wrong image and weapon and all weapons do zero damage



## Technical
* Create sprite sheet for Fighter and Mage. Create aesprite file with frames containing animation for default, attack and dead. 
* [DONE] Rename CreatureStats.texture to CreatureStats.sprite_frames



# To-Dos
* Clean up print statements
* Create aesprite file with frames for
  * Mage
  * Fighter
  * Skeleton
  * Skeleton Chief
* Create dead body for Fighter
* Create attack animation
  * Mage (dummy is done)
  * Fighter (dummy is done)
  * Skeleton (dummy is done)
  * Skeleton Chief (dummy is done)
* Update sprite frames using this new sprite sheet (default, attack, dead)
  * Fighter.tres
  * Mage.tres
  * Skeleton.tres
  * SkeletonChief.tres
* [DONE] Play attack animation of character
* [DONE] Play attack animation of monster
* Rename `default` animation to `idle` animation
* GameSystem should be an autoload
  * remove it from battle
  * remove signal battler_attacked, instead call GameSystem autoload directly

# Know-How



# Ideas
* Add logger to get rid of out commented print statement


