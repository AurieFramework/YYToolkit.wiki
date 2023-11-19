# You are reading the documentation of YYToolkit Legacy (v2.x.x) - for documentation on current-gen YYTK, see the [Homepage](https://github.com/AurieFramework/YYToolkit/wiki/Home).

---

Creates a native toast notification using the [Portable-File-Dialogs](https://github.com/samhocevar/portable-file-dialogs) API.

## Syntax
```cpp
void PopToastNotification(
    const std::string& Text,
    const std::string& Caption,
    int IconType
);
```

## Example look
![ExampleToast](https://user-images.githubusercontent.com/61205459/159413858-641f8005-051a-4355-8fbf-f7c1a4f3fb2f.png)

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
