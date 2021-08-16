So you're interested in modding through plugins or scripts?

Well let me show you around!

But before we start, let's first compare the industry standard, [UndertaleModTool](https://github.com/krzys-h/UndertaleModTool), with plugins and scripts.

| Action                | UndertaleModTool + UMT Scripts             | YYToolkit Plugins*                         | YYToolkit Scripts  |
|:-:|:-:|:-:|:-:|
| Version Support       | Bytecode 13 to 17                          | GMS 1.4 - GMS 2.3.x                        | Same as plugins    |
| Language              | GML for game code, C# for scripting        | C++                                        | Lua                |
| Code Editing          | VM only, requires modding the data.win     | VM + YYC, without editing game files       | Limited by the API |
| Graphics Editing      | Yes, VM + YYC                              | Not supported                              | Not supported      |
| Sound Editing         | Yes, VM + YYC                              | Not supported                              | Not supported      |
| Room Editing          | Yes, VM + YYC, clunky in GUI               | Yes, VM + YYC                              | Not supported      |
| Shader Editing        | Yes, VM + YYC                              | Not supported                              | Not supported      |
| Extensions Editing    | Yes, VM for sure, probably also for YYC    | Not supported                              | Not supported      |
| Variable Editing      | Yes, VM only                               | Yes, VM + YYC                              | Limited to numbers |
| Code Exports          | Yes, VM only                               | Not supported                              | Not supported      |
| Support for GMS 2.3+  | Most things are reserved for scripts       | Yes, with up-to-date structs               | Limited by the API |
| Modding Potential     | Can mod the data.win and audiogroup files  | The possibilities are virtually endless    | Limited by the API | 
| Platform Support      | Windows only because of WPF                | Windows only because of WinAPI             | N/A                |

### \* Please note that YYToolkit Plugins only mention official, already included support.
### \* Due to their nature, you *can* edit anything both in and outside the scope of the runner.

***
# Table of Contents - Plugins

- [1.0 - An introduction into plugins](https://example.com/)
  - [1.1 - Writing your first plugin](https://example.com/)
  - [1.2 - Plugin objects and you](https://example.com/)
  - [1.3 - Plugin unloading and why you should care](https://example.com/)
  - [1.4 - Interacting with the API](https://example.com/)
  - [1.5 - Plugins as game mods](https://example.com/)
- [2.0 - Advanced plugin usage](https://example.com/)
  - [2.1 - Using callbacks](https://example.com/)
  - [2.2 - Your new best friend, ``GetAPIVars()``](https://example.com/)
  - [2.3 - Calling non-exposed functions](https://example.com/)