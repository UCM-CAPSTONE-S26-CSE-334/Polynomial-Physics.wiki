# Design:
The screen recording is done via a script attached to a node that is placed into the scene from the start and called upon to handle recording stuff
> NOTE: It only works on the web version since that is where the game is meant to be run

# Decisions:
Every time the player starts the ball drop, it will ask the player to allow it to record the screen
> If the player accepts, it will assume yes for every subsequent recording attempt
> If the player says no, it will ask again on the next recording attempt
After the ball hits the goal, the player will be given the option to download the recording if they agreed to it
> To record the game it uses typical JavaScript to access the built in function of the browser
> > In order to store whether or not the player said yes, the JavaScript of the window itself needs to be used to avoid the hard resetting of the level process from wiping that data from memory

# Reasoning:
The game will record the ball as it drops to allow players to
The game will ask for permission in case the player wants privacy
It will not stop asking for permission until granted with each subsequent recording attempt because the only way to undo decisions if I make it like when accepted is via a refresh of the window and loss of progress
> If the player puts a lot of work into a setup but forgets to reenable it by refreshing then that will not be pleasant