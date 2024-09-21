# Requirements
## Business
* [DONE] Add range to range weapon
* [DONE] Add area of effect to RangedWeaponSelection based on weapon range
* Add sling as ranged weapon
* Add GameStartUI
  * [DONE] Add Start game button
    * [DONE] Remove PlayerStats.load_characters() form ItemData.ready()
  * Display title image
  * Display title
  * [DONE] Display version number in start menu and remove it from world




## Technical



# To-Dos



# Know-How



# Ideas
* Remove ranged weapons from Linda and Leon an put them in the armory of Hirschhorn Castle
* How to use Hurtbox of Battler to handle attacks and damage?
  * Display AreaOfEffect (Hitbox) always during the turn of the battler
  * All battlers in the AreaOfEffect (Hurtbox) are selectable targets
  * Battlers which are selectable targets, can highlight themselves
* Replace MeleeTargetSelection with RangedTagetSelection of range 1
