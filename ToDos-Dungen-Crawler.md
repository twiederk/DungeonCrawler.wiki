# Requirements
## Business
* Create dwarfen mine as dungeon containing encounters with monsters and treasure
* Add fog of war to dungeons 



## Technical



# To-Dos
* Use erase_cell
* _mirror_vector only mirrors from quadrant IV (+x, +y) to II (-x, -y)
  * It must also mirror to quadrant I (+x, -y)
  * It must also mirror to quadrant III (-x, +y)
  * vectors on mirror axis only mirror once with their positive coordinate
* write tests to remove clear_to_fog cells from FogOfWar tileset
* write tests to remove fog from position where player stands
  * call this method in ready of FogOfWar tile set
  * call this method every time the player moves
* remove print statements in FogOfWar
* remove manuall adding two vectors
  * fog_to_clear.append(Vector2(map_position.x + mirror.x, map_position.y + mirror.y))
  * fog_to_clear.append(Vector2(map_position.x + light_vector.x, map_position.y + light_vector.y))
* Draw areas in dungeon which can never be seen in black, that opening tiles with fog of war still show black.
* Due to moving only in four directions it is easy to determine the tiles which must be highlighted.
* Rename KoboldCave to DwarfCave
  * Update location on world map



# Know-How



# Ideas
* Left tiles can be displayed in gray
* Light source can have different radius and duration
* Display light source in HUD with animation
