# Requirements
## Business
* Display characters stats
  * Create own scene
  * Display idle animation of character
  * Display character name as title
  * Display Health Bar (see [color health bar](https://www.youtube.com/watch?v=h1HVNXPWB6w))
* [DONE] Leon should start game with full health (UF)
* [DONE] Display damage done by battler (see [Damage Popups](https://www.youtube.com/watch?v=a_gK4A7SjRI))
* [DONE] Bug: Items reappear after reloading Old Mine (UF)



## Technical
* [DONE] Characters should not be able to attack other characters



# To-Dos
* Check why hit points aren't displayed properly
* Add CharacterScreen to all maps
* Add CharacterScreen to battle
* Implement health bar with colors



# Know-How



# Ideas
* Avatar can move while ItemPickupScreen is displayed
* Continue button on ItemPickupScreen can lose focus, maybe just close item pickup screen by pressing space
* Create Battler scene and inherit Monster and Character from it
  * replace `const scene = preload` with `@export var`