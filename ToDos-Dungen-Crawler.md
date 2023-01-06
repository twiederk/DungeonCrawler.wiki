# Requirements
## Business
* The game must end (Level completed)
* Add counting of movement steps of character
* Add turn handling. End turn of character after movement and action is performed and switch to next character
* Share on discord



## Technical
* [DONE] GameSystem extends Reference instead of Object
* [DONE] Rename MonsterDictionary to MonsterHandbook
* [DONE] Add Suffix to scripts extending a sub class of Node
* Add dictionary called dungeon which contains the dictionary characters, monsters and items. Maybe store in a separate script.



# To-Dos
* The game must end (Level completed)
  * Create HUD to display "Level completed", the collected gold and the a Start button to start the level again
  * https://docs.godotengine.org/en/stable/getting_started/first_2d_game/06.heads_up_display.html



# Know-How
* [Five Must Have Code Patterns for Your Godot Game](https://www.youtube.com/watch?v=oIrvZDDWxhU)
* [5 INVALUABLE Godot Code Patterns](https://www.youtube.com/watch?v=UuEqUN98uZo)
* Watch videos of [GUT: Butch Teaches Typing](https://www.youtube.com/@butchteachestyping6796)
  * [Gut: Mocking Input and Double Jumping](https://www.youtube.com/watch?v=cRKppa9R7ZQ)
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)
* [Godot scenes and scripts are classes](https://docs.godotengine.org/en/stable/getting_started/workflow/best_practices/what_are_godot_classes.html)
* [How scripts work in the engine](https://docs.godotengine.org/en/stable/tutorials/best_practices/what_are_godot_classes.html)



# Ideas
* Maybe Game can be devided into Script of World and (new) Level.
  * World holds data and method about the whole game
  * Level holds data and methods belonging to each level
  * GameInit becomes LevelInit
* Create Script Item extends Reference. ItemArea2D becomes Composite with reference to Item holding gold variable.
* Publish release with every version. Add this point to DoD
* Move Fonts, Audio dir in Assets dir. Create dir for Images

