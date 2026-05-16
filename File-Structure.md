### NOTE: The root directory refers to the root of the project files. It is called "res://" in the Godot editor

# The Major Directories (By actual name)
* Builds
* Scenes
* Scripts

## Builds Directory
* When you make a build in Godot, this is where the files should be stored
* The format is that for each new build, you make a new subfolder that holds the build files

## Scenes Directory
* When you make a scene in Godot a new tscn file is made. The scenes directory holds all of them
* Uses subfolders to differentiate between different things such as testing, for the player, and line generation

## Scripts Directory
* Creating a script makes a new gd file. All such files should be held within this directory
* Subfolders are used to differentiate between scripts based on what they do
> * Some examples being for the player, for utility, and for the UI