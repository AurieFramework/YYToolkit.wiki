The PluginEntry routine is called exactly once when a plugin is loaded.

The core module of YYToolkit waits until all plugins are loaded before execution continues, and only then initializes the hooks.

Thus, one should avoid calling functions like MessageBoxA
# Example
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
This is an example of a PluginEntry function. See the example plugin source code for more information.

