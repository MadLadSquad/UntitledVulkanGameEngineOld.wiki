## Key based input
Key based input is when you bend input to a specific key. You can use
```cpp
KeyState Input::getKey(uint16_t keycode);
```
to check if a key executes a given action. Key constants are stored in `Keys.hpp` and are stored in the `Keys` namespace
## Action based input
Actions are basic structs that store a keycode. This keycode is stored in a keybind config file, which you or the user can edit. Using the
```cpp
InputAction& Input::getAction(const char* name);
```
you can get a reference to an action. After that you can check if the action is of a given state like this:
```cpp
auto& action = Input::getAction("fire");

if (action == Keys::KeyPressedEvent)
{
...
}
```