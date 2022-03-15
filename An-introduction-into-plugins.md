## A little prelude
Plugins are self-contained programs, programmed in C++. Thus, many C++ concepts apply. 

These guides assume you've had programming experience with C++, but if not, you can always refer to [sites like LearnCPP.com](https://www.learncpp.com/).

Of course, as with C++ itself, you won't become an expert overnight, but with a little patience, you'll get there; and these guides will show you the way.

## What are plugins, and why should I care?
Of course, your time is very valuable, and I wouldn't like to waste it with useless information.

Plugins interact with the game through various callbacks, and change game behavior by hooking functions or using the YYTK API.

The list of the YYTK API functions is in construction, so expect a link here in the future.

## Setting up the project

Setting up an example project is pretty easy, so here's a step-by-step guide to do it:
1) Set up a simple DLL project with Visual Studio (the integrated preset should do, assuming you disable precompiled headers)
2) Copy the SDK folder from the YYToolkit source code into your project
3) Define `YYSDK_PLUGIN` before `#include`-ing the SDK header
4) Define the [`PluginEntry()`](https://github.com/Archie-osu/YYToolkit/wiki/The-PluginEntry()-routine) routine
5) Compile in x86, run with YYToolkit
