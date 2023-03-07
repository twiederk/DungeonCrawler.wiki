# Requirements
## Business
* Create dwarfen mine as dungeon containing encounters with monsters and treasure
* Add fog of war to dungeons 



## Technical



# To-Dos
* write tests to remove fog from position where player stands
  * 
* remove manuall adding two vectors
  * fog_to_clear.append(Vector2(map_position.x + mirror.x, map_position.y + mirror.y))
  * fog_to_clear.append(Vector2(map_position.x + light_vector.x, map_position.y + light_vector.y))
* Draw areas in dungeon which can never be seen in black, that opening tiles with fog of war still show black.
* Due to moving only in four directions it is easy to determine the tiles which must be highlighted.
* Rename KoboldCave to DwarfCave
  * Update location on world map



# Know-How



# Ideas
* Fog of war
  * Left tiles can be displayed in gray
  * Clear cells only when avatar moves not every _process_physics call
* Light source can have different radius and duration
* Display light source in HUD with animation
