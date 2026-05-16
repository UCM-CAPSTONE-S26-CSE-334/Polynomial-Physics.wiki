# In Unity, you can make a function in a class that has "static" in the header. It allows you to do className.function(). Godot has this too
* Both make it so that you do not have to make an object instance of a class and just call the class's name
* The standard rules and behavior of static and non-static functions comes into affect as well

## Godot's implementation is a bit different from Unity's
* Within the gd script with the static function(s) do "class_name" followed the name you want the class to be referenced by when making calls to static functions within it
* Then put "static" followed by a space before the usual Godot function header
* You still need to include the "extends ..." part. If the script does not need to inherit from any Godot node, then can do "extends Object"

## Example Usage
* Godot out of the box has the ability go grab a node from the world by name with a path along the scene tree
> * However, it needs the node to exist before running the game
> * There is a way to dynamically grab a node from the scene tree from any node within it but the command is a bit tedious to repeatedly type
> * A good programmer would notice this and make the decision to put it in a function
> * However, you would still have to rewrite the function for every script that needs it
> * Instead of doing that, you can make it part of a static class
> * Now you can just call the class and call the function within it