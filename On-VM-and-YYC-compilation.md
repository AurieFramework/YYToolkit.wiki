As you may know, many GameMaker: Studio decompilers / modding tools fail when a game is compiled using YYC.

Since the early days of YYC, it's been regarded as this scary thing that makes modding tools not work.

Even now, the best-in-class modding tool that currently exists ([UndertaleModTool](https://github.com/krzys-h/UndertaleModTool)) brings up a warning whenever you open a YYC-compiled game.

To understand why this is, and what separates YYTK from other tools, let's see what options game developers have to build their games.
- VM (Virtual Machine)
- YYC (YoYo Compiler)

## Virtual Machine (VM) builds
Virtual Machine builds are what most GMS games use. It's how [Undertale](https://undertale.com)'s built, it's how [DELTARUNE](https://deltarune.com)'s built.

VM builds are very easily modifiable, as GML is only compiled to [bytecode](https://en.wikipedia.org/wiki/Bytecode), which is then interpreted by a virtual machine inside the runner.

This bytecode is stored inside the ``data.win`` file, inside the ``CODE`` chunk.

Thanks to this, you can use ``data.win`` files from a Linux build on Windows, provided you have a runner that works on Windows.

Of course the side effect of this is that code runs slower, as it has to:
1) Be fetched from the data.win file / some location it's mapped to in memory
2) Sent to the VM to execute
3) VM decodes the instruction
4) VM calls a function pointer from ``g_Instructions[index]``
5) C++ code takes over

So why is VM even used? It's quite simple. 
It has been around since the very beginning of GM 8.1, where it interpreted plain-text code.

![Source](https://user-images.githubusercontent.com/61205459/158808733-b23638bc-d4d1-4fc3-a61c-dddb4597618d.png)

## YoYo Compiler (YYC) builds
Now this is where it gets interesting. Remember the ``data.win`` file, it's ``CODE`` chunk, all that?

Well, the CODE chunk is gone (or empty on older versions), together with the ``VARI`` (variables) and ``FUNC`` (functions) chunks.