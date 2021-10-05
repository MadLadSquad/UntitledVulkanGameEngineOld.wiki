Undo and Redo in the engine are implemented using the `Transaction` system. This system is used by all of the Editor systems in order to track changes and accordingly go back and forwards in time. 

Transactions operate by having a simple interface to add a `Transaction`, a Transaction is a simple data type with all of the data needed for doing Undo/Redo operations. Base `Transaction` struct below:
```cpp
struct Transaction
{
    std::function<void(void)> undofunc;
    std::function<void(void)> redofunc;
};
```
Those 2 function pointers correspond to their respective actions. Once this struct is passed to the `StateTracker`, it will manage the passed struct accordingly

TODO