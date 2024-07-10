# Requirements
## Business
* [DONE] Add loot table to skeleton and skeleton chief
* [DONE] CharacterScreen should stay hidden or shown in maps depending on selection (add state to PlayerStats)
* [DONE] Update CharacterWidgets when Pedro heals the characters
* [DONE] Hide name and health bar from Character scene
* [DONE] Bug: Hide CharacterScreen in Goldhausen
* [DONE] Bug: CharacterScreen can't be shown in Old Mine



## Technical
* [DONE] Clean up naming of Autoloads



# To-Dos



# Know-How



# Ideas
* Bug: No items are dropped in exported game
* CharacterWidgets should be smaller (UF)
* BattleEndScreen should disappear with next input event
* ItemPickupScreen should disappear with next input event
* Monster may drop no item
* Added loot table class, which replaces loot table files
* Replace ItemData autoload with propery dynamically filled dictionary of items (weapons, armor, goods)
* Dead character should be displayed as dead when Battle starts
* Dead character should displayed dead body in CharacterWidget
* Remove name and health bar from Character
* Add signal max_hit_points changed to CreatureStats and connect it to CharacterWidget