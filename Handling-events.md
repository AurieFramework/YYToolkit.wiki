Events are a substantial part of making plugins, as they allow you to run code in-sync with the game.

All events (including custom ones) are handled by a plugin's event handler, the prototype of which can be seen below.

A plugin may register it's event handler routine by setting the `PluginHandler` pointer inside it's plugin object.

This should (but doesn't have to) be done in PluginEntry.

## Syntax
```cpp
YYTKStatus EventHandler(
    YYTKPlugin* PluginObject, // A pointer to the dedicated plugin object
    YYTKEventBase* Event // A pointer to the base event object, explained below.
);
```
## Parameters
#### PluginObject

The internal object representing a plugin entry. You may keep a pointer to this object, as it is always accessible throughout the lifetime of the plugin (ie. from the start of `PluginEntry()`, up until the end of the optional `PluginUnload`).

#### Event

This object is a pointer to a base class. The actual type is determined by the return value of ``Event->GetEventType()``, which returns a member of the ``EventType`` enum.

Here is a table of conversions:
| Event Type       | Conversion                             |
|:-:|:-:|
| EVT_CODE_EXECUTE | dynamic_cast<YYTKCodeEvent*>           |
| EVT_ENDSCENE     | dynamic_cast<YYTKEndSceneEvent*>       |
| EVT_MESSAGEBOX   | dynamic_cast<YYTKMessageBoxEvent*>     |
| EVT_PRESENT      | dynamic_cast<YYTKPresentEvent*>        |
| EVT_WNDPROC      | dynamic_cast<YYTKWindowProcEvent*>     |
| EVT_RESIZEBUFFERS| dynamic_cast<YYTKResizeBuffersEvent*>  |
| EVT_YYERROR      | dynamic_cast<YYTKErrorEvent*>          |
| EVT_CUSTOM       | Refer to the specific plugin's wiki    |
- Warning: Custom events, until SDK version 0.0.3, are not fully supported!
- For SDK versions 0.0.4+, refer to the `GetInternalName()` function.

# The YYTKEventBase object
Events, in their most basic form (ie. before they are converted to a full type), provide only two pure virtual functions.

Thus, you cannot instantiate objects of type `YYTKEventBase` - the YYTKEvent templated class should be used instead.

The available functions only provide ways of identifying the event, they DON'T allow you to interact with the event itself.

## `GetEventType()`
```cpp
virtual EventType GetEventType() const = 0;
```
This function returns an EventType variable, which you can then use to cast the object to it's rightful type (see the table below).

If the return value is `EVT_CUSTOM`, you may identify the event through it's name by calling the `GetInternalName()` function.

## `GetInternalName()`
```cpp
virtual const std::string& GetInternalName();
```

This function is only available for custom events. With built-in events, the return value is `""` (empty string).

In custom events, it should return a unique identifier for plugins to reliably capture this type of event.

If you're reading this in the future, chances are a "Making a custom event" wiki page exists, so read that for more info. 

# The YYTKEvent object
Events, once converted from their basic type (refer to the table above), have several functions available.

As of SDK version 0.0.4, the list is as follows:
## `Call()`
```cpp
_ReturnValue& Call(
    _FunctionArgs... Arguments
);
```
This function calls the function the game intended to call. You may change the call arguments as you wish, but make sure they remain valid, or else the game may freak out and crash / error in other ways.

The function returns a reference to the returned value, thus making stuff like ``Event->Call(...) = true;`` possible.

## `Function()`
```cpp
_Function Function() const;
```
This function returns a pointer to the original function the game intended to call. 

The function is marked as unsafe, due to the fact that calling it directly doesn't set any of the event's internal flags, like if you called the original yet.

This may be useful in-case you want to call the function after cancelling the event with `Cancel()`.
## `Arguments()`
```cpp
std::tuple<_FunctionArgs...>& Arguments();
```
This function returns a reference to a tuple, storing the original function arguments for the call.

You may extract these arguments by using a structured binding or a function like ``std::tie``.

See the example plugin for an example with ``std::tie`` (there's no structured binding example because I don't use them).
## `Cancel()`
```cpp
void Cancel(
    const _ReturnValue& Value // The value that should be returned by the game function
);
```
- **WARNING: This function is only available on SDK version 0.0.4 or newer!**

This function cancels the event by dismissing the call (the original function is never reached, unless explicitly called with `Function()`).
- Warning: Calling `Call()` after cancelling the event may affect the return value. Using `Function()` is thus recommended here.

This function is equivalent to doing:
```cpp
Event->CalledOriginal() = true;
Event->GetReturn() = Value;
```