The PluginUnload routine is called exactly once when a plugin is unloaded.

The core module of YYToolkit calls this function on all loaded plugins if unloaded itself (by pressing END).

Thus, one should avoid calling functions like `MessageBoxA` or `Sleep`, because it makes the tool wait until they return.

## Example
```cpp
YYTKStatus PluginUnload(
    YYTKPlugin* PluginObject // A pointer to the dedicated plugin object
)
{
    // Release buffers.
    // Remove function hooks (the ones not handled by YYToolkit's Core)
    return YYTK_OK; // Successful PluginUnload.
}
```
This is an example of a PluginUnload function.

## Syntax
```cpp
YYTKStatus PluginUnload(
    YYTKPlugin* PluginObject
);
```

## Parameters
_PluginObject_ 

The internal object representing a plugin entry. This object will cease to exist once the `PluginUnload` routine returns.

## Return Value

The function returns `YYTK_OK` if unloading succeeds. In other cases, it returns a matching YYTKStatus to help with troubleshooting.