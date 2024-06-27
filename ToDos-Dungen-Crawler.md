# Requirements
## Business
* Hirschhorn Village
  * [DONE] Bartender needs larger TalkDetectionZone (UF)
  * [DONE] Avatar always appears on bridge after leaving Hirschhorn village and can't get to castle then
  * [DONE] Bug: Camera limits allow to show areas outside of Hirschhorn villages
  * Bug: The Avatar can leave the map to the right of the village
* World
  * Move Avatar with pressed movement buttons (UF)
* Combat
  * [DONE] Hide facing direction (red square) when charater is dead



## Technical
* Remove character_positions and monsters_positions from Battlefield use characters and monsters of Battle instead



# To-Dos
* MapBorders
  * Which position must be set? Area2D, CollisionShape2D or Rect2?
  * fix test
  * arguments: limit and tile_size
  * south:
  * east:
  * west
* Person scene: change root node from CharacterBody2D to Area2D
* Location scene: property scene name should be of type PackedScene
* Framer in HirschhornVillage needs timeline
* Each Map needs its own subdirectory for timelines: Dialogic/HirschhornVillage, Dialogic/HirschhornCastle
* Check IntelliJ with Godot und Github Copilot


# Know-How



# Ideas
* Remove sound when text is displayed with Dialogic
* Analyse why it takes long to close the game
