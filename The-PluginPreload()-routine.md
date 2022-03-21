The PluginEntry routine is called exactly once when a plugin is loaded.

The core module of YYToolkit waits until all plugins are loaded before execution continues, and only then initializes the hooks.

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
This is an example of a PluginEntry function.

## Syntax
```cpp
YYTKStatus PluginPreload(
    YYTKPlugin* PluginObject
);
```

## Parameters
_PluginObject_ 

The internal object representing a plugin entry. You may save a pointer to this object.

## Return Value

The function returns `YYTK_OK` if initialization succeeds. In other cases, it returns a matching YYTKStatus to help with troubleshooting.

## Remarks

The `PluginPreload` routine must always be exported, or else initialization fails - any other functions defined in the plugin module (DLL) can optionally be exported as well.

Due to this function being called synchronously before any other initialization is done in the core, the following is prohibited inside the routine:
- Infinite loops.
- Recursive functions with no break conditions.
- Calling `LoadPlugin` or `UnloadPlugin` - this may load more plugins / unload the current one.
- Synchronizing with other threads - this can cause a deadlock.
- Calling game functions