Obstacles are not just things that block the player or things that break; they are also used to create crystals and even for making moving, solid boxes. Smash Hit doesn't know how a pyramidal crystal is different from a glass bar, other than that one gives balls upon being broken.

## Object Properties

### Obstacle

The name of the obstacle that should be loaded. Examples: `scoretop` (crystal), `bar` (glass bar), `framedwindow` (glass in Granny Smith moregames) and `beatmill` (mill that moves to a beat, unused normally).

### Template

Sets the template that the obstacle will use. See *[Templates](Templates)*.

### Mode

***Note**: This is currently broken and will not work properly, it needs to be fixed.*

Selects the game mode(s) which the obstacle will appear in.

### Hidden

Controls weather the obstacle will be shown to the player or if it will be hidden.

### Parameters

The parameters control what options are passed to the obstacle. Parameters can be used to customise how the obstacle looks or function, such as controlling the speed of a glass fan or the number of rays in a laser. They take the form `key=value` and there can be up to twelve. 

It is usually best to start using the parameters after the second one since the zeroth and sometimes first are used to pass in template options and would be overridden.