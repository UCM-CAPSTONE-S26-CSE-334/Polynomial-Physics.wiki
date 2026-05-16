### Important Note: The game supports mobile and keyboard controls and disables mobile controls when not running on a mobile device

# Mobile Controls
* Movement -> UI arrow buttons
* UI -> UI toggle button
* Line Interaction -> Hold touchscreen, tap touchscreen, drag around touchscreen

# Keyboard Controls
* Movement -> WASD keys
* Line Interaction -> Hold left mouse button, Press it, Drag while holding it

# Matching Controls
* UI -> End/Reset Game button, Reset Ball button
* Line Editing -> Line attribute menu

# Setting New Keybinds With The Godot Input Manager
* Understanding it and using the input manager is relatively straightforward
1. Go to Project > Project Settings > Input Map
> * "Project" is on the top left of the Godot editor
2. In the text box with a transparent text segment saying "Add New Action" put a name for what the keybind will trigger
3. Click on the "+ Add" button
4. Find it in the menu below that text box and find where the new keybind is located
5. Go to the far right of it and select the "+" button that when hovered over says "Add Event"
6. Assign the actual keybind there and you are good to go
* To actually use the keybind, you will need to use the input manager in a gd script and tell it what event to listen for using the name you gave in step 2. See the below for how
* You can set multiple keybinds to an event
> * I.e. set key "A" and left arrow key to the "move left" keybind

## In A gd Script, You Then Call Upon The Keybind
* Input.is_action_pressed("event name") is an example of a function that could be used to access the manager
> * There are others but the example shown fires when a key associated with the event name is pressed and only fires once
> * It is the equivalent of Unity's Input.GetKeyDown()
* There are other functions for other things like holding down the key