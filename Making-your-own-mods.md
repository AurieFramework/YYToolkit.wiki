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
- Tip: Read them in the order they're listed! It makes learning them feel more natural and easier.

- [An introduction into plugins](https://github.com/Archie-osu/YYToolkit/wiki/An-introduction-into-plugins)
- [The PluginEntry routine](https://github.com/Archie-osu/YYToolkit/wiki/The-PluginEntry()-routine)
- The PluginUnload routine (to be added)
- Calling the Core API (to be added)
- [Handling events](https://github.com/Archie-osu/YYToolkit/wiki/Handling-events)
