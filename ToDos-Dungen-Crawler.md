# Requirements
## Business
### Hirschhorn village
* [DONE] Healer Pedro should heal characters (UF)
### Battle
* [DONE] Display "You Won" when the player won the battle, currently it player is uncertain when the battle end so "suddenly" (UF)
* [DONE] Choose different starting frame for each monster, so they don't "dance" together
### Dialogic
* [DONE] Bug: All persons in Hirschhorn village talk, as the skeletons are already defeated (UF)
* [DONE] Bug: Dialogic displays "n]" (UF)
* [DONE] Bug: Avatar moves when selecting choices in Dialog timeline (UF)



## Technical
* [DONE] Remove all single sprites (Encounter, Person) and use sprite sheet instead
* [DONE] Person scene: change root node from CharacterBody2D to Area2D
* [DONE] CreatureStats of characters must be retained after battle
* [DONE] Create list of required tiles and sprites



# To-Dos




# Know-How



# Ideas
* private variables and functions names should start with an underscore (_)
* Close BattleEndPanel by pressing space
* Display more information at BattleEndPanel (gained XP, killed monsters, received coins, ...)
* Allow to set speed of monster movement animation
* Add healing spell
* Add animation to healing spell
* PlayerStats.character_stats should be private (_character_stats)
  
