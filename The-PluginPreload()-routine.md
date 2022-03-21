If Early Launch is enabled, the PluginPreload routine is called exactly once, before YYToolkit hands control over to the runner's ``main()`` function. 

It should be used for low-level hooks on functions that only get called early in the runner, and it is thus impossible to hook them later (within ``PluginEntry()``). 

It is not advised you use this function unless you absolutely need your plugin to respond to Early Launch being enabled.

This function is synchronous with YYToolkit's main thread, and **will** pause execution of the tool if one of the plugins implementing it gets into an infinite loop.

Thus, one should avoid calling functions like MessageBoxA, because it makes the tool wait until it's clicked off.
## Example
```cpp
DllExport YYTKStatus PluginPreload(
    YYTKPlugin* PluginObject // A pointer to the dedicated plugin object
)
{
    // Run pre-init hooks on low-level runner code
    return YYTK_OK; // Successful PluginPreload.
}
```
This is an example of a PluginPreload function.

## Syntax
```cpp
YYTKStatus PluginPreload(
    YYTKPlugin* PluginObject
);
```

## Parameters
#### PluginObject

The internal object representing a plugin entry. You may save a pointer to this object.

## Return Value

The function returns `YYTK_OK` if initialization succeeds. In other cases, it returns a matching YYTKStatus to help with troubleshooting.

## Remarks

The `PluginPreload` routine must always be exported, or else the function won't be called - any other functions defined in the plugin module (DLL) don't have to be exported, unless specified otherwise. 

This function will **NOT** be called on any versions earlier than v0.1.1! 

This function is only called if Early Launch is enabled.

If you decide to call built-in game functions, it may result in undefined behavior due to most of the runner's internal structures not being initialized by the time this function is called. 

To prevent this, consider moving the misbehaving code to ``PluginEntry()``. 
