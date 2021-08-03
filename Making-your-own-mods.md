So you're interested in modding through plugins or scripts?

Well let me show you around!

But before we start, let's first compare the industry standard, [UndertaleModTool](https://github.com/krzys-h/UndertaleModTool), with plugins and scripts.

| Action                | UndertaleModTool + UMT Scripts             | YYToolkit Plugins                      | YYToolkit Scripts  |
|:-:|:-:|:-:|:-:|
| Version Support       | Bytecode 13 to 17                          | Whatever you make it support! :D       | GMS 1.4 - GMS 2.3  |
| Language              | GML for game code, C# for scripting        | C++                                    | Lua                |
| Code Editing          | VM only, requires modding the data.win     | VM + YYC, without editing game files   | Same as plugins    |
| Graphics Editing      | Yes, VM + YYC                              | Not supported                   | Not supported      |
| Sound Editing         | Yes, VM + YYC                              | Not supported                             | Not supported         |
| Room Editing          | Yes, VM + YYC, although clunky in GUI      | Yes, if you understand YYG structures  | Not supported      |
| Shader Editing        | Yes, VM + YYC                              | Not supported                             | Not supported          |
| Extensions Editing    | Yes, VM for sure, probably also for YYC    | Not supported                              | Not supported          |
| Variable Editing      | Yes, VM only                               | Yes, VM + YYC (can edit directly in 2.3+)    | Limited to numbers |
| Code Exports          | Yes, VM only                               | Not supported               | Not supported      |
| GMS 2.3+ new features | Scripts can also edit new GMS 2.3 features | Yes, VM + YYC                    | Partially (use Lua alternatives) |
| Room for mods         | Can mod the data.win and audiogroup files  | Can do anything you create support for | Limited by the API | 