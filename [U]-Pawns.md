## Creation
1. Create the class using the BuildTool
2. Include the class' header into a player controler's header
3. Use the standart make functioe
4. You have a Pawn ready to go
## Usage
Pawns are objects in the scene containing a camera, they are used to represent a player's character in the world. They are controlled by a player controller and it can switch between them on demand. Semantically pawns should control player input and player specific state only, related to the pawn or the physical player character, since state like scores should be kept under the player state class

Camera setup coming soon!
## Casting
Pawns, like any other types, use the standard cast function to convert generic pointer types into their base type