# Requirements
## Business
* [DONE] Add range to range weapon
* [DONE] Add area of effect to RangedWeaponSelection based on weapon range
* [DONE] Add GameStartUI




## Technical



# To-Dos
* Fix unit tests
* Display area of effect always when player wants to attack, even if none of only one enemy is in range. 


# Know-How



# Ideas
* Use hexagon battlefield
* Add sling as ranged weapon
* Remove ranged weapons from Linda and Leon an put them in the armory of Hirschhorn Castle
* How to use Hurtbox of Battler to handle attacks and damage?
  * Display AreaOfEffect (Hitbox) always during the turn of the battler
  * All battlers in the AreaOfEffect (Hurtbox) are selectable targets
  * Battlers which are selectable targets, can highlight themselves
* Replace MeleeTargetSelection with RangedTagetSelection of range 1
