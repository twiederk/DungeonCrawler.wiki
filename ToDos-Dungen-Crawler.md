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
* Monster should signal item_dropped to battle, to instanciate item in battle
* Battle ends even when there are still drop items available
* Characters must be able to pickup dropped items


# Know-How



# Ideas
* Added loot table class, which replaces loot table files
* Replace ItemData autoload with propery dynamically filled dictionary of items (weapons, armor, goods)
* Dead character should be displayed as dead when Battle starts
* Dead character should displayed dead body in CharacterWidget
* Remove name and health bar from Character
* Add signal max_hit_points changed to CreatureStats and connect it to CharacterWidget