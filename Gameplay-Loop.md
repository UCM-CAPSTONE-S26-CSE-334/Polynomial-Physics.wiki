### This assumes you understand what the game is about. See the [summmary](https://github.com/cse120-ucm/S26-CSE-334-8/wiki/Gameplay-Summary) if you do not

# The Game Has 3 Major States
1. Create and manage existing lines
2. Ball in transit
3. Ball dropped out of bounds or made it to the goal

## Line Creation and Management State
* The player can:
> * Move
> * Hide and unhide the UI
> * Create lines
> * Delete lines
> * Change lines
> * Initiate the ball drop
> * Reset the ball position
* The player in this state will be placing their lines and dragging them around to form a track
* Lines are created by storing entering the coefficients and x-bounds in the line attribute menu and pressing the appropriate button
* There is also a button to reset the web page to the game's main menu or close the game depending on if is locally running or on the web

## Ball In Transit State
* The controls are locked
* The ball is released and physics takes affect on it
* The player camera starts tracking the ball as it falls
* The player can reset the ball position during this using the UI button
* During this state, the player is really just observing the ball and how things play out

## Ball Dropped Out Of Bounds or Made It To The Goal State
* The controls are still locked, but a menu is visible on the screen
* That menu gives the player 3 options:
> * Reset entirely (erase placed lines and re-randomize the goal and ball positions)
> * Reuse the setup while erasing placed lines
> * Reuse the setup while keeping placed lines intact
* During this state, the player will be able to see their score and decide how they want to proceed

### Summary
The player creates polynomials, edits them, and deletes them using the line attribute menu. They move around and drag and drop lines as they see fit. Once they are satisfied they initiate the ball drop and watch it fall and collide with different lines. If the ball falls out of bounds, they are given restart options. But if the ball reaches the gaol, they are given those options and showed their score.