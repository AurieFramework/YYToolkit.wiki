## A little prelude
Plugins are self-contained programs, programmed in C++. Thus, many C++ concepts apply. 

These guides assume you've had programming experience with C++, but if not, you can always refer to [sites like LearnCPP.com](https://www.learncpp.com/).

Of course, as with C++ itself, you won't become an expert overnight, but with a little patience, you'll get there; and these guides will show you the way.

## What are plugins, and why should I care?
Of course, your time is very valuable, and I wouldn't like to waste it with useless information.

Plugins interact with the game through various callbacks, and change game behavior by hooking functions or using the YYTK API.

They take form of DLLs, which are then loaded by YYToolkit's Core during its loading process.

Being native code, they have direct access to the runner's memory, and are free to implement exported functions, which other DLLs may use to off-load work (it's thus possible to have a "mod library" of sorts, which implements common functions that more plugins use).

However, due to plugins being very low-level, you have to be careful not to corrupt the internal YYToolkit or runner structures.

It is recommended you use the YYTK API to interact with the game, although if you know what you're doing, you can do pretty much anything you could ever dream of.

The YYTK API is split in two major parts - the internal API (which you shouldn't use), and the public API (which is documented on this wiki).

I don't recommend using the internal API unless **you absolutely need to do so**, as the functions may change / disappear without prior notice.
## Setting up the project

Setting up an example project is pretty easy, so here's a step-by-step guide to do it:
1) Set up a simple DLL project with Visual Studio (the integrated preset should do, assuming you disable precompiled headers)
2) Copy the SDK folder from the YYToolkit source code into your project
3) Define `YYSDK_PLUGIN` before `#include`-ing the ``SDK/SDK.hpp`` header
4) Define the [`PluginEntry()`](https://github.com/Archie-osu/YYToolkit/wiki/The-PluginEntry-routine) routine
5) Compile in x86 Release, and run the game with YYToolkit.
- **Note: If you're compiling YYTK from source, ensure that the Core / Plugin architecture matches!**
  - Not following this rule may result in undefined behavior due to debug padding!
