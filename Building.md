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

# Invoking CMake

It's recommended that a folder called **build** is created on the root of your repo, and **CMake** is invoked from there ("out of tree" build).

If building **without Halley tools**, some variant of this should work:

```batch
cmake -G "Visual Studio 15 2017 Win64" -DHALLEY_PATH=../halley -DBUILD_HALLEY_TOOLS=0 -DBUILD_HALLEY_TESTS=0 -DCMAKE_INCLUDE_PATH="path\to\include" -DCMAKE_LIBRARY_PATH="path\to\libs" -DBOOST_ROOT="path\to\boost" -DBoost_USE_STATIC_LIBS=1 ..
```

If building **with Halley tools**, then you'll need to enable that flag, and help CMake find boost, for example:

```batch
cmake -G "Visual Studio 15 2017 Win64" -DHALLEY_PATH=../halley -DBUILD_HALLEY_TOOLS=1 -DBUILD_HALLEY_TESTS=0 -DCMAKE_INCLUDE_PATH="path\to\include" -DCMAKE_LIBRARY_PATH="path\to\libs" -DBoost_USE_STATIC_LIBS=1 -DBOOST_LIBRARYDIR="c:\Boost\lib" -DBOOST_INCLUDEDIR="c:\Boost\include\boost-1_66" ..
```

# Build!

If everything went well, then you've probably managed to get through the hardest part, so you should be able to just build the project now!