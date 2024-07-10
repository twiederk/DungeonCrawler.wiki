# Requirements
## Business
* Add loot table to skeleton and skeleton chief
* [DONE] CharacterScreen should stay hidden or shown in maps depending on selection (add state to PlayerStats)
* [DONE] Update CharacterWidgets when Pedro heals the characters
* [DONE] Hide name and health bar from Character scene
* [DONE] Bug: Hide CharacterScreen in Goldhausen
* [DONE] Bug: CharacterScreen can't be shown in Old Mine



## Technical
* [DONE] Clean up naming of Autoloads



# To-Dos
* Test manually if Avatar can still pickup items
* If an item is picked up by a character, it must be removed from Battle.items array. If not the battle never ends.
* Fix unit tests



# Know-How



# Ideas
* Avatar doesn't need to be a CharacterBody, use Area2D instead
* Monster may drop no item
* Added loot table class, which replaces loot table files
* Replace ItemData autoload with propery dynamically filled dictionary of items (weapons, armor, goods)
* Dead character should be displayed as dead when Battle starts
* Dead character should displayed dead body in CharacterWidget
* Remove name and health bar from Character
* Add signal max_hit_points changed to CreatureStats and connect it to CharacterWidget