# Requirements
## Business
* [DONE] Display grid on battlefield
* Add monster with ranged weapon
* Play sound when player moves



## Technical
* [DONE] Create BaseCreatureWidget scene and inherit CharacterWidget and MonsterWidget from it



# To-Dos
* Refactor TargetSelection.get_selectable_targets that it can be used by CharacterBattler and MonsterBattler
  * Pass monsters or characters array instead of battlefield, so the TargetSelection just searches through the array without knowing if it is looking form monsters or characters


# Know-How



# Ideas
* Create BaseCreatureScreen scene and inherit PartyScreen and MonsterScreen from it
* Battler._on_animation_finished seems odd. Can it be removed or at least renamed to _on_attack_animation_finished?
* Can RayCasts be removed from MonsterBattler or CharacterBattler or even Battler?
* Display area of effect for different TargetSelections (Image with alpha value or _draw())

