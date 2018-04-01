# Requirements
Halley is written in **C++14**. It builds on **Windows** (32 and 64), **MacOS**, and **Linux**. It requires **Visual Studio 2017** (Visual Studio 2015 is temporarily supported) on Windows, and a reasonably up to date **gcc** or **clang** on the other platforms.

A recent version (3.10+) of CMake is required to build the project.

Halley also requires the following dependencies:
* Boost (headers only unless building tools)
* libogg
* libvorbis
* Lua 5.3
* SDL 2.0.2 (recomended: 2.0.7+) (only for PC ports)
* yaml-cpp (if building tools)
* Freetype 2 (if building tools)
* Recent version of Windows SDK (only for Windows)