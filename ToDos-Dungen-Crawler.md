# Requirements
## Business
* [DONE] Magic Missile does only 1d4 damage
* [DONE] Add different projectiles to to ranged weapons.
* Add moving during target selection



## Technical
* Update DoD
  * Use pull request to merge code
  * drop Version page, because it is replaced by releases


# To-Dos
* ✅The arrow keys are always active and always for walking
* ✅The area of effect follows the player
* ✅Press [A] to show area of effect (READY -> TARGETING)
* ✅Press [ESC] to hide area of effect (TARGETING -> READY)
* ✅Press [A] in TARGETING attacks target
* ✅Press [Page up/down] to select next target
* ✅When the action changes, the area of effect changes
* ✅When turn ends area of effect disappears
* ✅Remove BattleState.TARGETING
* ✅When player moves selectable targets are updated
* Bug: When TargetSelection can be created more than once when pressing A again 
* Bug: When weapon is swapped to other character. This characters TargetSelection is shown

# Know-How



# Ideas
* Add outline to crossbow and sling image
* Add club as weapon
* Add skeleton with club
* Loot
  * Monsters can drop up to 4 items which can be placed in the tile on the battlefield where the monster was killed
  * Loot can be created out of inventory of monster
  * Monster may drop no item
* Create ProjectileResource to store SpriteFrames and velocity
* Fill ProjectileData with data from access database
* Rotate projectile in proper direction