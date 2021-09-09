The PluginEntry routine is called exactly once when a plugin is loaded.

The core module of YYToolkit waits until all plugins are loaded before execution continues, and only then initializes the hooks.

Thus, one should avoid calling functions like MessageBoxA, because it makes the tool wait until it's clicked off.
## Example
```cpp
DllExport YYTKStatus PluginEntry(
    YYTKPlugin* PluginObject // A pointer to the dedicated plugin object
)
{
    // Initialize the plugin, set callbacks inside the PluginObject.
    // Set-up buffers.
    return YYTK_OK; // Successful PluginEntry.
}
```
This is an example of a PluginEntry function.

## Syntax
```cpp
YYTKStatus PluginEntry(
    YYTKPlugin* PluginObject
);
```

## Parameters
_PluginObject_ 

The internal object representing a plugin entry. You may keep a pointer to this object, as it is always accessible throughout the lifetime of the plugin (ie. from the start of `PluginEntry()`, up until the end of the optional `PluginUnload`)

## Return Value

The function returns `YYTK_OK` if initialization succeeds. In other cases, it returns a matching YYTKStatus to help with troubleshooting.

## Remarks

The `PluginEntry` routine must always be exported, or else initialization fails - any other functions defined in the plugin module (DLL) can optionally be exported as well.

Due to this function being called synchronously before any other initialization is done in the core, the following is prohibited inside the routine:
- Infinite loops.
- Recursive functions with no break conditions.
- Calling `LoadPlugin` or `UnloadPlugin` - this may load more plugins / unload the current one.
- Hooking already hooked functions - this can cause a crash.
- Synchronizing with other threads - this can cause a deadlock.

The following is 100% safe:
- Open, read from, and write to files.
- Allocate memory and initialize dynamic data structures (avoiding the functions listed above).
- Set global pointers to `nullptr`, putting off the initialization of dynamic members.
- Call game functions that do not rely on hooks.