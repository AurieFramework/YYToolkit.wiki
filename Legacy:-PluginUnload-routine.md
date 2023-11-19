# You are reading the documentation of YYToolkit Legacy (v2.x.x) - for documentation on current-gen YYTK, see the [Homepage](https://github.com/AurieFramework/YYToolkit/wiki/Home).

---

The PluginUnload routine is called exactly once when a plugin is unloaded.

It handles releasing of resources, and removal of callbacks.

The plugin's [PluginEntry](https://github.com/AurieFramework/YYToolkit/wiki/Legacy:-PluginEntry-routine) should set the pointer to this function in `PluginObject->PluginUnload`. If no routine exists, this pointer is set to `nullptr`.

## Example
```cpp
YYTKStatus PluginUnload()
{
    // Release buffers.
    // Remove function hooks (the ones not handled by YYToolkit's Core).
    return YYTK_OK; // Successful PluginUnload.
}
```
This is an example of a PluginUnload function.

## Syntax
```cpp
YYTKStatus PluginUnload();
```
## Parameters
This function has no parameters.

## Return Value

The function must return `YYTK_OK` if unloading succeeds. In other cases, it returns a matching `YYTKStatus` to help with troubleshooting.