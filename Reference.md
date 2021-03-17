# Types
> Engine/Core/Core/Types.hpp
```cpp
UVK::TArray<T> - std::vector<T>

UVK::FVector - glm::vec3

UVK::FVector2 - glm::vec2

UVK::FVector4 - glm::vec4

UVK::EntityPool - entt::registry;

UVK::Actor - entt::entity

UVK::String - const char*
```
# Defines
> Engine/Core/Core/Defines.hpp
```cpp
UVK_API 

std_filesystem - std::filesystem/std::experimental::filesystem
```
# Enums
> Engine/ThirdParty/logger/UVKLog.h
```cpp
enum LogType
{
    WARNING,
    ERROR,
    NOTE,
    SUCCESS,
    MESSAGE
};
```
> Engine/Renderer/OpenGL/Components/GLShader.hpp
```cpp
enum UVK::ShaderImportType
{
	SHADER_IMPORT_TYPE_FILE,
	SHADER_IMPORT_TYPE_STRING,
	SHADER_IMPORT_TYPE_SPIR
};
```
# Classes
## Scriptable objects
> Engine/GameFramework/Actors/APawn.hpp
- UVK::APawn
> Engine/GameFramework/GameplayClasses/*.hpp
- UVK::GameInstance
- UVK::GameState
- UVK::PlayerState
- UVK::PlayerController
### Functions
```cpp
virtual void beginPlay() = 0;
virtual void tick(float deltaTime) = 0;
virtual void endPlay() = 0;
```
## Audio2D
> Engine/Audio/2D/Audio2D.hpp
UVK::Audio2D
### Functions
```cpp
void play();
ALuint addSoundEffect(const char* filename);
void removeSoundEffect(ALuint buffer);
void init();
```
## SoundSource2D
> Engine/Audio/2D/Audio2D.hpp
UVK::SoundSource2D
### Functions
```cpp
SoundSource2D(bool bLoop, float nPitch, float nGain);
~SoundSource2D();
void play(ALuint buff);
```
## Events
> Engine/Core/Events/Events.hpp
UVK::Events
### Functions
```cpp
void callTick(float deltaTime);
void callBegin();
void callEnd();
void createObj(ScriptableObject* sco);
```
## GLMesh
> Engine/Renderer/OpenGL/Components/GLMesh.hpp
UVK::GLMesh
### Functions
```cpp
void createMesh(GLfloat* vertices, uint32_t* indices, uint32_t vertexNum, uint32_t indexNum);
void render();
void clear();
```
## GLShader
> Engine/Renderer/OpenGL/Components/GLShader.hpp
UVK::GLShader
### Functions
```cpp
void createFromString(const char* vertex, const char* fragment);
void createFromFile(const char* vLocation, const char* fLocation);
GLuint getProjectionLocation();
GLuint getModelLocation();
void useShader();
void clearShader();
```
## GLRenderer
> Engine/Renderer/OpenGL/GLRenderer.hpp
UVK::GLRenderer
### Functions
```cpp
explicit GLRenderer(Level* level, bool& bUsesEditor);
void createWindow(Level* level) noexcept;
```
## InputSystem
> Engine/Core/Events/Input/InputSystem.hpp
UVK::Input
### Functions
```cpp
void inputKeyEvent(int key, int event, std::function<void(void)>func);
void inputMouseMove(std::function<void(void)>func);
void inputMouseButton(int key, int event, std::function<void(void)>func);
void inputScrollWheel(std::function<void(void)> func);
void callKeyEvents(int& button, int& action);
void callMouseMoveEvents();
void callMouseClickEvents(int& button, int& action);
void callScrollWheelEvents();
```
## Level
> Engine/GameFramework/GameplayClasses/Level/Level.hpp
UVK::Level
### Functions
```cpp
virtual void tick(float deltaTime) = 0;
virtual void beginPlay() = 0;
virtual void endPlay() = 0;

static void saveEntity(YAML::Emitter& out, Actor act);
static void save(String location, String name);
static void open(String file) noexcept;

void beginAutohandle() const;
void tickAutohandle(float deltaTime) const;
void endAutohandle() const;
```
### Variables
```cpp
GameInstance* gameInstance;
GameMode* gameMode;
```
## Registry
> Engine/Core/Core/Registry.hpp
UVK::Registry
### Functions
```cpp
template<typename T> auto& addComponent(Actor& act);

void createActor(const std::string& name);

template<typename T> auto& getComponent(Actor& act);

void destroyActor(Actor& act);

template<typename T> void removeComponent(Actor& act);

template<typename T> bool hasComponent(Actor& act);
```
## Renderer
> Engine/Renderer/Renderer.hpp
UVK::Renderer
### Functions
```cpp
Renderer(UVK::Level* lvl, bool bUsesEditor);
void switchRenderer();
void saveSettings() const;
```
## Texture
> Engine/Renderer/Textures/Texture.hpp
UVK::Texture
### Functions
```cpp
explicit Texture() const :location(loc) {}
void load();
void destroy();
std::string& getLocation();
int& getWidth();
int& getHeight();
GLuint& getImage();
```
## Utility
> Engine/Core/Core/Utility
Utility
### Functions
```cpp
static void toLower(std::string& str);
static void toUpper(std::string& str);
static const char* toLowerNStr(std::string& str);
static const char* toUpperNStr(std::string& str);
static void sanitiseFilepath(std::string& str, bool bInput);
```
## VulkanRenderer
> Engine/Renderer/Vulkan/VulkanRenderer.hpp
UVK::VulkanRenderer
### Functions
```cpp
void start();
```
## Window
> Engine/Renderer/Window/Window.hpp
UVK::Window
### Functions
```cpp
void createWindow();
void dumpConfig();
void destroyWindow();
void setTitle(const std::string& newTitle) const;

[[nodiscard]] GLFWwindow* getWindow() const;
[[nodiscard]] FVector2 getLastMousePosition() const;
[[nodiscard]] FVector2 getCurrentMousePosition() const;
[[nodiscard]] FVector2 getMousePositionChange() const;
[[nodiscard]] FVector2 getScrollVal() const;

void setCursorVisibility(bool bIsVisible);

int getBufferWidth();
int getBufferHeight();
```
# Structs
> Engine/GameFramework/Components/Components.hpp
```cpp
UVK::CoreComponent
UVK::MeshComponentRaw
UVK::MeshComponent
UVK::AudioComponent2D
UVK::AudioComponent3D
```
# Globals
## Window
> Engine/Renderer/Window/Window.hpp
`inline UVK::Window currentWindow`
## Registry
> Engine/Core/Core/Registry.hpp
```cpp
inline UVK::EntityPool pool;
inline uint64_t id = 0;
inline UVK::Registry registry;
```
## Utility
> Engine/Core/Core/Utility.hpp
`inline Utility utility;`
## Audio2D
> Engine/Audio/2D/Audio2D.hpp
`inline UVK::Audio2D audio2d;`
## World Settings
> Engine/Renderer/EditorUI/WorldSettings.hpp
```cpp
static void WorldSettings::display(UVK::FVector4 color, UVK::FVector4 ambientLight, std::string name)
```
## Statistics
> Engine/Renderer/EditorUI/Statistics.hpp
```cpp
static void Statistics::display()
```
## Save level
> Engine/Renderer/EditorUI/SaveLevel.hpp
```cpp
static void SaveLevel::display(bool& bOpen, std::string& location, std::string& name);
```
## Filesystem
> Engine/Renderer/EditorUI/Filesystem.hpp
```cpp
static void Filesystem::display(UVK::Texture& folder, UVK::Texture& audio, UVK::Texture& model)
```
## Details Panel
> Engine/Renderer/EditorUI/DetailsPanel.hpp
```cpp
static void DetailsPanel::display(entt::entity ent)
```
# Constants
> Engine/Core/Events/Input/Keys.hpp
```cpp
namespace Keys
{
    constexpr int UnknownKey = GLFW_KEY_UNKNOWN;
    constexpr int Space = GLFW_KEY_SPACE;
    constexpr int Apostrophe = GLFW_KEY_APOSTROPHE;
    constexpr int Comma = GLFW_KEY_COMMA;
    constexpr int Minus = GLFW_KEY_MINUS;
    constexpr int Period = GLFW_KEY_PERIOD;
    constexpr int Slash = GLFW_KEY_SLASH;
    constexpr int Zero = GLFW_KEY_0;
    constexpr int One = GLFW_KEY_1;
    constexpr int Two = GLFW_KEY_2;
    constexpr int Three= GLFW_KEY_3;
    constexpr int Four = GLFW_KEY_4;
    constexpr int Five = GLFW_KEY_5;
    constexpr int Six = GLFW_KEY_6;
    constexpr int Seven = GLFW_KEY_7;
    constexpr int Eight = GLFW_KEY_8;
    constexpr int Nine = GLFW_KEY_9;
    constexpr int Ten = GLFW_KEY_SEMICOLON;
    constexpr int Equal = GLFW_KEY_EQUAL;
    constexpr int A = GLFW_KEY_A;
    constexpr int B = GLFW_KEY_B;
    constexpr int C = GLFW_KEY_C;
    constexpr int D = GLFW_KEY_D;
    constexpr int E = GLFW_KEY_E;
    constexpr int F = GLFW_KEY_F;
    constexpr int G = GLFW_KEY_G;
    constexpr int H = GLFW_KEY_H;
    constexpr int I = GLFW_KEY_I;
    constexpr int J = GLFW_KEY_J;
    constexpr int K = GLFW_KEY_K;
    constexpr int L = GLFW_KEY_L;
    constexpr int M = GLFW_KEY_M;
    constexpr int N = GLFW_KEY_N;
    constexpr int O = GLFW_KEY_O;
    constexpr int P = GLFW_KEY_P;
    constexpr int Q = GLFW_KEY_Q;
    constexpr int R = GLFW_KEY_R;
    constexpr int S = GLFW_KEY_S;
    constexpr int T = GLFW_KEY_T;
    constexpr int U = GLFW_KEY_U;
    constexpr int V = GLFW_KEY_V;
    constexpr int W = GLFW_KEY_W;
    constexpr int X = GLFW_KEY_X;
    constexpr int Y = GLFW_KEY_Y;
    constexpr int Z = GLFW_KEY_Z;
    constexpr int LeftBracket = GLFW_KEY_LEFT_BRACKET;
    constexpr int Backslash = GLFW_KEY_BACKSLASH;
    constexpr int RightBracket = GLFW_KEY_RIGHT_BRACKET;
    constexpr int GraveAccent = GLFW_KEY_GRAVE_ACCENT;
    constexpr int WorldOne = GLFW_KEY_WORLD_1;
    constexpr int WorldTwo = GLFW_KEY_WORLD_2;
    constexpr int Escape = GLFW_KEY_ESCAPE;
    constexpr int Enter = GLFW_KEY_ENTER;
    constexpr int Tab = GLFW_KEY_TAB;
    constexpr int Backspace = GLFW_KEY_BACKSPACE;
    constexpr int Insert = GLFW_KEY_INSERT;
    constexpr int Delete = GLFW_KEY_DELETE;
    constexpr int RightArrow = GLFW_KEY_RIGHT;
    constexpr int LeftArrow = GLFW_KEY_LEFT;
    constexpr int DownArror = GLFW_KEY_DOWN;
    constexpr int UpArrow = GLFW_KEY_UP;
    constexpr int PageUp = GLFW_KEY_PAGE_UP;
    constexpr int PageDown = GLFW_KEY_PAGE_DOWN;
    constexpr int Home = GLFW_KEY_HOME;
    constexpr int End = GLFW_KEY_END;
    constexpr int CapsLock = GLFW_KEY_CAPS_LOCK;
    constexpr int ScrollLock = GLFW_KEY_SCROLL_LOCK;
    constexpr int NumLock = GLFW_KEY_NUM_LOCK;
    constexpr int PrintSceen = GLFW_KEY_PRINT_SCREEN;
    constexpr int Pause = GLFW_KEY_PAUSE;
    constexpr int F1 = GLFW_KEY_F1;
    constexpr int F2 = GLFW_KEY_F2;
    constexpr int F3 = GLFW_KEY_F3;
    constexpr int F4 = GLFW_KEY_F4;
    constexpr int F5 = GLFW_KEY_F5;
    constexpr int F6 = GLFW_KEY_F6;
    constexpr int F7 = GLFW_KEY_F7;
    constexpr int F8 = GLFW_KEY_F8;
    constexpr int F9 = GLFW_KEY_F9;
    constexpr int F10 = GLFW_KEY_F10;
    constexpr int F11 = GLFW_KEY_F11;
    constexpr int F12 = GLFW_KEY_F12;
    constexpr int F13 = GLFW_KEY_F13;
    constexpr int F14 = GLFW_KEY_F14;
    constexpr int F15 = GLFW_KEY_F15;
    constexpr int F16 = GLFW_KEY_F16;
    constexpr int F17 = GLFW_KEY_F17;
    constexpr int F18 = GLFW_KEY_F18;
    constexpr int F19 = GLFW_KEY_F19;
    constexpr int F20 = GLFW_KEY_F20;
    constexpr int F21 = GLFW_KEY_F21;
    constexpr int F22 = GLFW_KEY_F22;
    constexpr int F23 = GLFW_KEY_F23;
    constexpr int F24 = GLFW_KEY_F24;
    constexpr int F25 = GLFW_KEY_F25;
    constexpr int NumPadZero = GLFW_KEY_KP_0;
    constexpr int NumPadOne = GLFW_KEY_KP_1;
    constexpr int NumPadTwo = GLFW_KEY_KP_2;
    constexpr int NumPadThree = GLFW_KEY_KP_3;
    constexpr int NumPadFour = GLFW_KEY_KP_4;
    constexpr int NumPadFive = GLFW_KEY_KP_5;
    constexpr int NumPadSix = GLFW_KEY_KP_6;
    constexpr int NumPadSeven = GLFW_KEY_KP_7;
    constexpr int NumPadEight = GLFW_KEY_KP_8;
    constexpr int NumPadNine = GLFW_KEY_KP_9;
    constexpr int NumPadDecimal = GLFW_KEY_KP_DECIMAL;
    constexpr int NumPadDivide = GLFW_KEY_KP_DIVIDE;
    constexpr int NumPadMultiply = GLFW_KEY_KP_MULTIPLY;
    constexpr int NumPadSubstract = GLFW_KEY_KP_SUBTRACT;
    constexpr int NumPadAdd = GLFW_KEY_KP_ADD;
    constexpr int NumPadEnter = GLFW_KEY_KP_ENTER;
    constexpr int NumPadEqual = GLFW_KEY_KP_EQUAL;
    constexpr int LeftShift= GLFW_KEY_LEFT_SHIFT;
    constexpr int LeftControl = GLFW_KEY_LEFT_CONTROL;
    constexpr int LeftAlt= GLFW_KEY_LEFT_ALT;
    constexpr int LeftSuper = GLFW_KEY_LEFT_SUPER;
    constexpr int RightShift = GLFW_KEY_RIGHT_SHIFT;
    constexpr int RightControl = GLFW_KEY_RIGHT_CONTROL;
    constexpr int RightAlt = GLFW_KEY_RIGHT_ALT;
    constexpr int RightSuper = GLFW_KEY_RIGHT_SUPER;
    constexpr int Menu = GLFW_KEY_MENU;

    constexpr int MouseButton1 = GLFW_MOUSE_BUTTON_1;
    constexpr int MouseButton2 = GLFW_MOUSE_BUTTON_2;
    constexpr int MouseButton3 = GLFW_MOUSE_BUTTON_3;
    constexpr int MouseButton4 = GLFW_MOUSE_BUTTON_4;
    constexpr int MouseButton5 = GLFW_MOUSE_BUTTON_5;
    constexpr int MouseButton6 = GLFW_MOUSE_BUTTON_6;
    constexpr int MouseButton7 = GLFW_MOUSE_BUTTON_7;
    constexpr int MouseButton8 = GLFW_MOUSE_BUTTON_8;
    constexpr int MouseButtonLast = GLFW_MOUSE_BUTTON_LAST;
    constexpr int MouseButtonLeft = GLFW_MOUSE_BUTTON_LEFT;
    constexpr int MouseButtonRight = GLFW_MOUSE_BUTTON_RIGHT;
    constexpr int MouseButtonMiddle = GLFW_MOUSE_BUTTON_MIDDLE;

    constexpr int MouseScrollUp = 0;
    constexpr int MouseScrollDown = 1;
    constexpr int MouseScrollRight = 2;
    constexpr int MouseScrollLeft = 3;

    constexpr int KeyPressedEvent = GLFW_PRESS;
    constexpr int KeyReleasedEvent = GLFW_RELEASE;
    constexpr int KeyRepeatEvent = GLFW_REPEAT;
}
```