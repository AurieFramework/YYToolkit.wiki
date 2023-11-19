# You are reading the documentation of YYToolkit Legacy (v2.x.x) - for documentation on current-gen YYTK, see the [Homepage](https://github.com/AurieFramework/YYToolkit/wiki/Home).

---

Writes output to stdout, without breaking console input / output like regular printf.

## Syntax
```cpp
void PrintMessage(
    Color_t color,
    const char* fmt,
    ...
);
```

## Parameters
#### color
The color in which the text will be printed. Use ``CLR_DEFAULT`` for the default color.

#### fmt

A format string to be printed - the formatting is same as in [printf](https://www.cplusplus.com/reference/cstdio/printf/)

#### ... (variadic arguments)

Other arguments, the types to pass may change depending on the format string - same as in [printf](https://www.cplusplus.com/reference/cstdio/printf/)