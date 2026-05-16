### Important Note: Mobile refers to things like phones and tablets. Not laptops

### Godot Has Built-In Support For Touchscreen Taps
You can use this to handle touch controls but if you grab the position of the touch, then it must be translated from the position on the screen to within the world space because it only gives you the coordinates relative to the screen space

### Mobile Users Do _NOT_ Have A Keyboard
If you implement a feature for computers that triggers from a key press that is fine. But you will need to add a way to do so without the keyboard as well. Seems obvious but completely slipped the mind of the programmer working on controls and UI toggle until they tried testing on mobile and realized it.