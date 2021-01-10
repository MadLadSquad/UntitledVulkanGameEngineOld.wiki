# Types
- TArray: std::vector
- Model: glm::mat4
- FVector: glm::vec3
- FVector4: glm::vec4
- String: const char*
- EntityPool: entt::registry
- Actor: entt::entity
# Defines
- UVK_API: 
# Functions
## Registry
- void createActor(std::string name): creates an actor from a name
- template<typename T> auto& addComponent(Actor& act): adds a component to an actor and returns a reference to it
- template<typename T> auto& getComponent(Actor& act): gets a component reference from an actor
- template<typename T> bool hasComponent(Actor& act): returns wether or not an actor has a component
- template<typename T> void removeComponent(Actor& act): removes a component from an actor
- void destroyActor(Actor& act): destroys an actor
## Utility
- const char* toLower(const char* str): makes a const char* lower case
- const char* toUpper(const char* str): makes a const char* upper case
## Events
- void createObj(ScriptableObject* sco): adds a scriptable object to the event system
- void callEnd(): calls the `endPlay` functions
- void callBegin(): calls the `beginPlay` functions
- void callTick(float deltaTime): calls the `tick` functions
## GLRenderer
- void createWindow(): Creates a window and runs the renderer
## Level
- void saveEntity(YAML::Emitter& out, Actor act): saves an entity to a level file
- void save(String output, String name): creates/saves to a level file
- void open(String file): opens a level file
- void setGameInstance(GameInstance* instance): sets a game instance
- void setGameMode(GameMode* mode): sets the current game mode
- GameMode* getGameMode(): returns the current game mode      
- GameInstance* getGameInstance(): return the current game instance                      
# Interfaces
## Scriptable Object
- virtual void tick(float deltaTime): calls events every frame in the renderer
- virtual void beginPlay(): calls events at the creation of the renderer
- virtual void endPlay(): calls events at the destruction of the renderer
### Inheriting classes
- Game Instance: the instance of the application
- Game State: tracks the state of the game
- Game Mode: the rules of the game
- Player State: tracks the state of the player
- Player Controller: interface to pawns 
- Pawn: an actor that the player controls
## Level
- virtual void tick(float deltaTime): calls events every frame in the renderer
- virtual void beginPlay(): calls events at the creation of the renderer
- virtual void endPlay(): calls events at the destruction of the renderer
# Global variables
- EntityPool pool: the global entity pool
- Registry registry: the global registry
- UVKLog logger: the global logger