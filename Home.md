# Setting Up: #
* Download the repository as a zip file.
* Extract the file at a desire location.
* Launch Unity
* Within Unity go to Project -> Open. Select the folder extracted from the zip file.
* Once it is open, you should go into Assets/Scenes and select Demo
* This scene will have some objects initialized:
    * SceneBase contains all the objects, cameras, scripts, and interfaces(Do not delete them).
    * Initial Objects contains some objects initialized before runtime, you can use them, delete them, or do something similar.
    * The rest below are some example path segments, which you can use, remove, or edit to your liking.

# Starting Point: #
* Ensure you have a main.txt file in `Assets/StreamingAssets/Text Files` with a function named main.
    * This is where the parsing will start

# Example input text file: #
![](https://web.engr.oregonstate.edu/~kopchom/CS_46X/example_text_file.png)

The first, capitalized parameters in each command are the built-in keywords that the program recognizes. Additional parameters are specific to the function, and can vary in size. Please read the function documentation below for more information. Lines containing `//` will be ignored, as well as empty lines. Commands are sorted by time, and will be executed in that order.

# Keyword documentation: #
## INCLUDE <filename\>
* Marks the given text file as a reference, allowing its function to be used with the CALL command
* **Note:** gets text file by name from `Assets/StreamingAssets/Text Files` folder
* Example: `INCLUDE Reference.txt`
## FUNCTION <function name\>
* Marks the start of the function bounds
* Example: `FUNCTION Main`
* **Note:** This is optional, the lower bound will be assumed to be the first command of the file if not used.
## END <function name\>
* Marks the end of the function bounds
* Example: `END Main`
* **Note:** This is optional, the upper bound will be assumed to be the last command of the file if not used.
## CALL <function name\> (optional: <timeMultiplier>)
* Adds the contents of the function with the given name starting at the current time, optionally at a different pace.
* **Notes:** 
* Examples: 
    * `CALL Main`
    * `CALL NewFunction 4`
* **Notes:** 
    * Make sure that you have the necessary include statement(s), or it will not be able to find the desired function.
    * When no FUNCTION or END is specified in a file, you can call that file is by its name.
        * Example: Want to use what is in func.txt -> `CALL func`
## TIME <value\>
* Sets the timestamp for the commands that follow it
* **Notes:** 
    * Any command before the first TIME command will have a timestamp of 0
    * The final TIME command sets the duration of the scene, at which all execution and running commands will stop. Make sure to have at least one or there will be no time for anything to run.
* Examples:
    * `TIME 1`
    * `TIME 3.6`
## CREATE <object name, prefab name\> _<x position, y position, z position\>_
* **Note:** gets prefab by name from `Assets/Resources/Prefabs` folder
* Examples: 
    * `CREATE NewCar Car`
    * `CREATE NewCar Car 0 0 5`
## DESTROY <object name\>
* Removes the first object with the given name from the scene
* Example: `DESTROY NewCar`
## SETOBJECELL <object name, cell name, value(s)\>
* Sets the value of the specified cell to the specified value instantaneously
* valid cell names:
    * Transform.position (x, y, z)
        * Transform.position.x 
        * Transform.position.y
        * Transform.position.z
    * Transform.rotation (x, y, z)
        * Transform.rotation.x
        * Transform.rotation.y
        * Transform.rotation.z
    * Transform.scale (x, y, z)
        * Transform.scale.x OR length
        * Transform.scale.y OR height
        * Transform.scale.z OR width
    * Renderer.material.color (r, g, b)
        * **Note:** all values between 0 and 1, default is 1
        * red
        * green
        * blue
        * alpha OR transparency
    * Animator
        * **Note:** gets animator controller by name from `Assets/Resources/Animators` folder
* Examples:
    * single value - `SETOBJCELL Car height 2`
    * three values - `SETOBJCELL Car Transform.rotation 90 90 90`
    * animator - `SETOBJCELL Car Animator SpinOut`
## DYNUPDATECELL <object name, cell name, duration(seconds)\> FROM <initial value(s)\> TO <final value(s)\>
* Sets the value of the specified cell from the initial value to the final value over the duration
* valid cell names:
    * Transform.position (x, y, z)
        * Transform.position.x 
        * Transform.position.y
        * Transform.position.z
    * Transform.rotation (x, y, z)
        * Transform.rotation.x
        * Transform.rotation.y
        * Transform.rotation.z
    * Transform.scale (x, y, z)
        * Transform.scale.x OR length
        * Transform.scale.y OR height
        * Transform.scale.z OR width
    * Renderer.material.color (r, g, b)
        * **Note:** all values between 0 and 1, default is 1
        * red
        * green
        * blue
        * alpha OR transparency
* Examples:
    * single value - `DYNUPDATECELL Car Transform.position.x 2 FROM 0 TO 10`
    * three values - `DYNUPDATECELL Car Transform.position 2 FROM 0 0 0 TO 10 5 0`
## PATH <new path name\> [(+/-)path segment 1,...]
* Creates a new path at (0, 0, 0) by chaining together a variable amount of path segments
* Each path segment needs a + or - in front of it to indicate whether it should go forwards or backwards
* Tip: use SETOBJCELL on the new path to move it to the coordinates of the object you want to move along it
## MOVE <object name, path name, duration> (optional: ROTATION <x, y, z>)
* Moves the specified object along the specified path, over the duration
* Example: `MOVE NewCar CurvyPath 2`
* **Note:** Prefabs have an inherent rotation, so you may need an offset to make them face forward on the path. This can be done with either the optional section of this command or using SETOBJCELL.
## REMOVEFROMPATH <object name>
* Removes the specified object from the current path it is following
* Example: `REMOVEFROMPATH NewCar`
## PAUSE
* Pauses the scene
* Clicking the resume UI button will allow the scene to continue playing.
## LOOKAT <object name>
* Sets the viewing camera to follow the specified object
* You can still press the change camera button to switch targets
* **Note:** An object can only be targeted if it has a renderer component(since bounds are required).
* Example: `LOOKAT NewCar`

# Creating Path Segments #
To create a Path segment in the unity editor, we use Path Creator Assets by Sebastian Lague[1].

![](https://web.engr.oregonstate.edu/~kopchom/CS_46X/path_screenshot.png)

1. Add a new object to the scene
2. Apply Path Creator component to that object

    a. The blue dots are the control points, which control the shape of the curve between two anchor points

    b. The red dots are the anchor points, which control the length of the path

    c. To extend or create more path you can press (Shift + left click) anywhere on the screen, or on an existing path to add another anchor points to that existing path

    d. To remove or delete paths you can press (Ctrl + left click) at any anchor point to remove them.

3. Path controller

    ![](https://web.engr.oregonstate.edu/~kopchom/CS_46X/path_menu_screenshot.png)

    When you open the path in the inspector window, it will display a menu of options:

    a. Control Spacing: adjust the look of the path by controlling all the control points at the same time.

    b. Closed Path: Checking off this path will create a closed path; all anchor points will be connected to another

    c. Enable Transform: Will allow the path to be controlled by:

      ![](https://web.engr.oregonstate.edu/~kopchom/CS_46X/transform_menu_screenshot.png)

      * Move

      * Rotate

      * Scale

# Viewing Controls #
* Camera:
    * The main camera’s position can be controlled by the arrow keys or WASD keys on a computer, and its viewing angle can be adjusted by clicking/tapping and dragging along the screen.
    * The “Reset Camera” button restores the camera’s default position and viewing angle.
* Change Camera:
    * Clicking this button will switch the camera to follow behind objects in the scene that have the “Player” tag applied to them. The camera will cycle through all such objects before returning to the main camera.
* Pause/Play:
    * Clicking this button will toggle all animations in the scene between paused and playing states.
* Playback Speed:
    * This dropdown will change the playback speed of the entire scene and all animations within it.
* Slider:
    * Adjusting the slider will control the timeline of the animation. The scene will always be unpaused after changing the time, and the scene will only change time once the slider is let go.

# External Sources

[1] Lague, S (2019) Bézier Path Creator asset package (Version 1.2) [Source Code]. [https://assetstore.unity.com/packages/tools/utilities/b-zier-path-creator-136082](https://assetstore.unity.com/packages/tools/utilities/b-zier-path-creator-136082)

[2] A dog's life software (2021) Outdoor Ground Textures (Version 1.2.1) [Assets] [https://assetstore.unity.com/packages/2d/textures-materials/floors/outdoor-ground-textures-12555#description](https://assetstore.unity.com/packages/2d/textures-materials/floors/outdoor-ground-textures-12555#description)

[3] ESsplashkid (2018) Bulk Container (Version 1.0) [Assets] [https://assetstore.unity.com/packages/3d/props/industrial/bulk-container-110387](https://assetstore.unity.com/packages/3d/props/industrial/bulk-container-110387)

[4] Polygrunt Studios (2020) POLYGRUNT - Construction Vehicles (Version 1.1) [Assets] [https://assetstore.unity.com/packages/3d/vehicles/land/polygrunt-construction-vehicles-168884](https://assetstore.unity.com/packages/3d/vehicles/land/polygrunt-construction-vehicles-168884)

[5] ZAKMAN (2022) Rock_Pack (Version 1.1) [Assets] [https://assetstore.unity.com/packages/3d/environments/landscapes/rock-pack-210536](https://assetstore.unity.com/packages/3d/environments/landscapes/rock-pack-210536)

[6] Synty Studios (2023) Simple Town Lite - Cartoon Assets (Version 1.0) [Assets] [https://assetstore.unity.com/packages/3d/simple-town-lite-cartoon-assets-43480](https://assetstore.unity.com/packages/3d/simple-town-lite-cartoon-assets-43480)