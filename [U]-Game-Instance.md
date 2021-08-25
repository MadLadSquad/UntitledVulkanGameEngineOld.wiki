## Usage
The game instance class is created on the installation of the project. It functions as a persistent class to manage global application states. For example you might use the game instance to store player names, playtime, load and unload player save files and more

The game instance is the first class to be created after the engine is started up. Unlike other gameplay classes it has no tick event since other classes should read and write to the data contained in the game instance
## Functions
#### Exit
Closes the application
## Casting
You can use the standard casting function to cast a generic pointer to a pointer of it's base type