# You are reading the documentation of YYToolkit Legacy (v2.x.x) - for documentation on current-gen YYTK, see the [Homepage](https://github.com/AurieFramework/YYToolkit/wiki/Home).

---

Removes a function from the callback table.

## Syntax
```cpp
YYTKStatus PmRemoveCallback(
    CallbackAttributes_t* CallbackAttributes
);
```

## Parameters
#### CallbackAttributes
The callback identifier returned by [PmCreateCallback](https://github.com/Archie-osu/YYToolkit/wiki/The-PmCreateCallback-routine).

## Return Value

The function returns ``YYTK_OK`` on success.

If the ``CallbackAttributes`` parameter is null, the function returns ``YYTK_INVALIDARG``.

If the ``CallbackAttributes`` object no longer exists in the internal table, the function returns ``YYTK_NOT_FOUND``.
