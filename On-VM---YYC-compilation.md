As you may know, many GameMaker: Studio decompilers / modding tools fail when a game is compiled using YYC.

Since the early days of YYC, it's been regarded as this scary thing that makes modding tools not work.

Even now, the best-in-class modding tool that currently exists ([UndertaleModTool](https://github.com/krzys-h/UndertaleModTool)) brings up a warning whenever you open a YYC-compiled game.

To understand why this is, and what separates YYTK from other tools, let's see what options game developers have to build their games.
- VM (Virtual Machine)
- YYC (YoYo Compiler)

## Virtual Machine (VM) builds
Virtual Machine builds are what most GMS games use. It's how [Undertale](https://undertale.com)'s built, it's how [DELTARUNE](https://deltarune.com)'s built.

VM builds are very easily modifiable, as GML is only compiled to bytecode, which is then interpreted by a virtual machine inside the runner.

Thanks to this, you can use ``data.win`` files from a Linux build on Windows, provided you have a runner that works on Windows.



