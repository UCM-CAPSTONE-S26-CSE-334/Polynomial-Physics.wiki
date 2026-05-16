# Original Plan
* Keyboard controls only until things are working
* No upper limit to polynomial degree
* 2 control states:
> * can move, drag lines around, and select them
> * cannot move, but can change the line attributes and create new ones
* Did not have a delete or update button
* Had an "End" button that closes the game

## Reasoning
* Mobile support could come later once everything was working
* Did not realize that the polynomial shapes stopped being unique after degree 3
* Wanted to get the core gameplay working first before adding in the QOL features like update and delete buttons

# Updated Plan
* point tracking
* Movement states merged into 1
* Update and Delete line buttons
* "End" button changes behavior and displayed text based on whether on web or running locally
> * If running locally, it says "End" and closes the game
> * If running on the web, it says something along the lines of "Reset" and reloads the page to the main menu
* Mobile support via UI buttons and touchscreen usage
* other QOL such as highlighting selected line and making the attribute menu reflect the values of the selected line

## Reasoning
* The gameplay loop was there and so mobile support was next
* The end button as it was did not work properly when running on the web and needed some work

### Programming
Godot does not come with a prebuilt way to distinguish between a tap followed by an instant release and holding the key down. So the logic for pressing and holding was split into multiple functions that check for whether the player tapped the key, is holding it down, or released the key. The functions utilize timestamps to track timing and learn what action was taken. When a line is selected, it is processed by the script that handles player controls and passes it to the line attribute menu (the Player_UI.gd script) via a function that handles reflecting the selected line's attributes. Due to how the UI and the main scene were developed, some code is duplicated but only one copy is ever used. Essentially, at the start, the main game scene started as a test scene but was good enough to be the main scene. The script attached to the root node handled creating the player's UI on top of the other stuff. The UI was really good in its initial incomplete state and so the UI creation code was copied over to a different script and updated to fully reflect the planned UI. Most of the code was commented out as it being copied but some functions were kept there so if a UI behavior can't be found in the player UI script check the root node's attached script.