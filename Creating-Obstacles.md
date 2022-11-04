Obstacles are not just things that block the player or things that break; they are also used to create crystals and even for making moving, solid boxes. Smash Hit doesn't know how a pyramidal crystal is different from a glass bar, other than that one gives balls upon being broken.

## Object Properties

<img src="https://user-images.githubusercontent.com/73200930/167758070-ac8b920d-3b82-4dce-800d-b2e93ffea95f.png" alt="Screenshot from 2022-05-11 02-40-20" align="right">

### Obstacle

Since version 2.0.0, you have the option to use a dropdown to select which obstacle you want this to be or to continue typing the file name manually.

#### Manual

The name of the obstacle that should be loaded. Examples: `scoretop` (crystal), `bar` (glass bar), `framedwindow` (glass in Granny Smith moregames) and `beatmill` (mill that moves to a beat, unused normally).

#### Using the obstacle picker

Click <kbd>Use obstacle chooser</kbd> to replace the text box with a dropdown menu.

Now, click the drop down that says "Obstacle" (it should be "Crystal: Pyramidal" by default). Using this menu, you can change which obstacle that you want this to be.

*Note: Since beta 1.99.18, it is now possible to add custom obstacles to this menu without editing Blender Tools files.*

### Template

*See also: [Templates](Templates)*

Sets the template that the obstacle will use.

### Mode

Selects the game mode(s) which the obstacle will appear in. Hold <kbd>Shift</kbd> to select more than one game mode at a time.

### Hidden

Controls weather the obstacle will be shown to the player or if it will be hidden.

### Parameters

The parameters control what options are passed to the obstacle. Parameters can be used to customise how the obstacle looks or function, such as controlling the speed of a glass fan or the number of rays in a laser. They take the form `key=value` and there can be up to twelve. 

It is usually best to start using the parameters after the second one since the zeroth and sometimes first are used to pass in template options and would be overridden.

## Adding custom obstacles to the chooser

Go to your Blender Tools folder (`C:/Users/%USERNAME%/Smash Hit Blender Tools` on Windows or `~/Smash Hit Blender Tools` on Linux and macOS) and create a text file called `obstacles.txt`.

> Hint: On Windows, it's just `obstacles` if you don't have viewing file extensions enabled.

Now, edit the new file. To add an obstacle, create a line with `obstacleFileName=Obstacle display name` where there are no spaces between the `=` on either side. To add more obstacles, just create new lines in the same format.

For example, if I had `box`, `scorebig` and `foxtoy` as obstacles, I might make the file:

```
box=Box
scorebig=Score Big
foxtoy=Fox toy
```

Invalid lines (those without an `=`) and lines that start with `#` will be treated as comments.

## Design Tips

  * When an obstacle has an obvious bottom, its location should be flush with the surface which it is sitting on.