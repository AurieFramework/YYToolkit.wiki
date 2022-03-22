Creates a native toast notification using the [Portable-File-Dialogs](https://github.com/samhocevar/portable-file-dialogs) API.

## Syntax
```cpp
void PopToastNotification(
    const std::string& Text,
    const std::string& Caption,
    int IconType
);
```

## Parameters
#### Text

The body text of the toast notification.

#### Caption

The title text of the toast notification. On Windows 10, it is displayed bold.

#### IconType

Determines which icon to display along with the message

| Integer Value |      Icon     |
| ------------- | ------------- |
| 0             | Information (ℹ️) icon  |
| 1             | Warning (⚠️) icon  |
| 2             | Error (❌) icon  |
| 3             | Question (❓) icon  |
