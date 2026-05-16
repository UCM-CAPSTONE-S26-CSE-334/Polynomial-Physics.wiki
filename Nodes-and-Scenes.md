Documentation: https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html

Godot 4 crash course: https://www.youtube.com/playlist?list=PL4cUxeGkcC9iHCXBpxbdsOByZ55Ez4bgF

# In Unity, A Scene Is A Separate Game World
* every time you want a unique world configuration, you make a new scene
* Godot works differently when it comes to scenes
* Godot scenes are more akin to Unity prefabs but are not the same

# How It Works In Godot
* All Godot projects can be thought of as a tree of nodes
* Each scene in Godot has a root node which can be changed
> * If you have a scene but do not want the root node to be the default Node2D you can change it by setting another node to be the new root
* Essentially, scenes and prefabs (premade combinations) are one in the same and the difference is how a scene is used

## Nodes
* The building block of Godot (images, sounds, etc.)
* To create parts of your game, you create different nodes and assemble them under a root node
> * For example, if you were to make a player then you would make a root node named "Player" or something like that and then create child nodes that can hold various components such as custom scripts
* If you wanted to just add a script without adding an additional visual object to the scene (the equivalent of a Unity empty GameObject), you just make a Node2D or Node3D node

## Scenes
* They organize and display the nodes under them
> * The root of the scene is the node at the top of the hierarchy (like in all trees)
> * In the above example, "Player" is what the scene is named
* You can place multiple scenes in the game world together
> * For example, you might place down hilly terrain scene and then place a bunch of tree scenes
* you can place scenes in other scenes so if you want to emulate the Unity scene, you just need to setup a scene node and then place all your terrain scene and other scenes within it and you have it
> * you can also change what scene is loaded in during gameplay via code in a gd script
* This is why nodes and scenes can be thought of as the same thing (prefabs are scenes made to act as premade configurations that can be reused in other scenes)

## Scene management
* In the file manager you can make folders and store the scenes (which are saved with a .tscn file extension)
* To view a specific scene in the editor, you just need to double click it and it will do so
* It is IMPORTANT to note that if you move the location of a scene and then try to save with ctrl+s, it will work but it will not update the existing file and instead make a new file that has the scene data to be saved
> * You will need to close the editor's tab that views the scene and reselect the scene in its new location on the bottom left corner file viewer
* If you use the triangular play button that represents running the whole project, it will require a main scene that can be set in the project settings. You do not have to use this though as you can instead choose to run the specific scene you are viewing
> * The options are all in the same area but you will need to hover your mouse over the icons briefly to see what they represent

## Assembling Game Worlds With Scenes
* The easiest way to add a scene is to drag and drop the scene file onto the game world
* You will then need to right click and activate the "Editable Children" button if you want to be able give each instance of the scene in the world different values
> * It is tedious to do as you cannot bulk toggle
> * However, you can copy and paste said node. Just make sure that you select the node you want to paste it as the child of if you do not want to paste it as a child of the node you are copying
> * Be careful as a change could end up messing with the original scene file
> * Changes made to a scene when saved will affect other instances of itself that have been placed in other scenes