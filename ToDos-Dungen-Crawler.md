# Requirements
## Business
* Add treasure to dungeon (UF)
* [DONE] Highlight the current character
* Share on discord


## Technical
* [DONE] Create code template for GUT tests in Godot editor
* [DONE] Rename GameLogic to Game
* [DONE] Add test for emit_signal



# To-Dos
* rename function from "got_picked_up" to picked
* write tests for picking up and item
  * GameInit.create_items
  * Item._on_Item_body_entered
  * Character._onItem_got_picked_up
* character should gain gold
* place more gold items in the dungeon



# Know-How
* [Five Must Have Code Patterns for Your Godot Game](https://www.youtube.com/watch?v=oIrvZDDWxhU)
* [5 INVALUABLE Godot Code Patterns](https://www.youtube.com/watch?v=UuEqUN98uZo)
* Watch videos of [GUT: Butch Teaches Typing](https://www.youtube.com/@butchteachestyping6796)
  * [Gut: Mocking Input and Double Jumping](https://www.youtube.com/watch?v=cRKppa9R7ZQ)
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)


# Ideas
* Write down coding patterns in Godot
* Check Assets from Humble Bundles for treasure and furniture (stairs)
  * Create overview of asset sets to show what they contain
* Create ItemCatalog to provide items like the MonsterDictionary
* Support different items (accessory, armor, boot, drops, food, glove, helmet, material, pill, potion, quest, ring, shield, skill, weapon)
* Rename MonsterDictionary to MonsterHandbook
* Add tests and refactor Game._ready() function
* Add dictionary called dungeon which contains the dictionary characters, monsters and items. Maybe store in a separate script.

