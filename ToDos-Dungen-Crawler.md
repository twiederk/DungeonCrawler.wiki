# Requirements
## Business
* Bug: If more than one item is dropped in the same place. The state PlayerStats.display_item_pickup_screen gets wrong. Maybe display items in one ItemPickupScreen then.
* Bug: Continue button on ItemPickupScreen can lose focus, maybe just close item pickup screen by pressing space
  * Display message about picking up an item in endless MessageScroll like: "Linda hat Schwert aufgenommen"
  * Check for tutorials about endless MessageScroll
* Display output text in window in game. This window can be shown or hidden.
* [DONE] Create dead body for Fighter
* [DONE] Create attack animation (Skeleton, Skeleton Chief)
* [DONE] Bug: Leon disappears behind dead character of Linda (UF)



## Technical



# To-Dos
* exported project to create release artifact
* add MessageScroll to World, HirschhornCastle, HirschhornVillage, OldMine, Goldenhause
```
extends RichTextLabel

var max_lines := 100  # Maximum number of lines to keep

func _ready():
    self.scroll_active = true  # Enable scrolling

func add_message(text: String):
    # Append new text at the end
    self.add_text(text + "\n")
    # Check if the total line count exceeds the maximum allowed
    if self.get_line_count() > max_lines:
        # Calculate how many lines to remove
        var lines_to_remove = self.get_line_count() - max_lines
        # Remove lines from the beginning
        for i in range(lines_to_remove):
            self.remove_line(0)
    # Scroll to the bottom to ensure the new text is visible
    self.scroll_to_line(self.get_line_count())
```

# Know-How



# Ideas
* Remove AnimationPlayer from Character and Monster. Instead play sound diretly with AudioStreamPlayer


