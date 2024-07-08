# Requirements
## Business
* [DONE] Display characters stats
* [DONE] Leon should start game with full health (UF)
* [DONE] Display damage done by battler (see [Damage Popups](https://www.youtube.com/watch?v=a_gK4A7SjRI))
* [DONE] Bug: Items reappear after reloading Old Mine (UF)



## Technical
* [DONE] Characters should not be able to attack other characters



# To-Dos
Bug: Hide CharacterScreen in Goldhausen
Bug: CharacterScreen can't be shown in Old Mine


# Know-How



# Ideas
* Avatar can move while ItemPickupScreen is displayed
* Continue button on ItemPickupScreen can lose focus, maybe just close item pickup screen by pressing space
* Create Battler scene and inherit Monster and Character from it
  * replace `const scene = preload` with `@export var`
* Display color Health Bar (see [color health bar](https://www.youtube.com/watch?v=h1HVNXPWB6w))
