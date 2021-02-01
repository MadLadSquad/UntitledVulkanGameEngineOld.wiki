A level is at the center of your game. It manages classes such as 
- Game mode
- Game state
- Player state
- Player controller
- Player default pawn

These classes are used to enable scripting in the game engine

The level class can also open, close, save and create new level files. But remember `Level files ≠ Levels` because level files are just actors and components saved to a file while Levels are a type of scriptable object.
## Events
As all scriptable objects do a level has 3 events:
- Begin
- Tick
- End

Which are called at the game loop at their respectible time.
## Structure of a level
A level can hold the following classes
- Game mode
- Game state
- Player state 
- Player controller
- Player default pawn

The level also directly uses the following classes
- Renderer
- Game instance

## Important level functionality
It is important to know that the mosg important functionality of a level is to open, close, save and create level files

TODO