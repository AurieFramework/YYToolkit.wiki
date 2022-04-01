Writes output to stdout, without breaking console input / output like regular printf.

## Syntax
```cpp
void PrintMessage(
    const char* fmt,
    ...
);
```

## Example look
TODO

## Parameters
#### fmt

A format string to be printed - the formatting is same as in [printf](https://www.cplusplus.com/reference/cstdio/printf/)

#### ... (variadic arguments)

Other arguments, the types to pass may change depending on the format string - same as in [printf](https://www.cplusplus.com/reference/cstdio/printf/)