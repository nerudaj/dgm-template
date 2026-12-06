[![CI-Windows](https://github.com/nerudaj/dgm-template/actions/workflows/ci-windows.yml/badge.svg?branch=main)](https://github.com/nerudaj/dgm-template/actions/workflows/ci-windows.yml) [![CI-Android](https://github.com/nerudaj/dgm-template/actions/workflows/ci-android.yml/badge.svg?branch=main)](https://github.com/nerudaj/dgm-template/actions/workflows/ci-android.yml) [![CI-Ubuntu](https://github.com/nerudaj/dgm-template/actions/workflows/ci-ubuntu.yml/badge.svg)](https://github.com/nerudaj/dgm-template/actions/workflows/ci-ubuntu.yml) [![Static-Analysis](https://github.com/nerudaj/dgm-template/actions/workflows/static-analysis.yml/badge.svg)](https://github.com/nerudaj/dgm-template/actions/workflows/static-analysis.yml)

# dgm project template

## AI Contribution Policy

AI-generated contributions are prohibited.

## Table of Contents

- [Project structure](#project-structure)
- [Documentation](#documentation)
  - [Customizing template](#customizing-template)
  - [Propagating CMake variables into native code](#propagating-cmake-variables-into-native-code)
- [Building for Windows](#building-for-windows)
  - [Dependencies](#dependencies)
  - [Configuration & compilation](#configuration--compilation)
- [Building for Android](#building-for-android)
  - [Dependencies](#dependencies-1)
  - [Setup](#setup-1)
  - [Signing APKs](#signing-apks)
- [Building for Ubuntu](#building-for-ubuntu)
- [Who's using this?](#whos-using-dgm-template)
- [Known issues](#known-issues)

## Project structure

 * `assets` - All runtime assets that will be packaged and distributed with the game go here. If you respect the structure of subfolders, your assets will be autoloaded into `dgm::ResourceManager` on start of the app.
 * `assets-private` - Assets that should be under version control, but not directly installed with the game, such as application icon or project files for Gimp or similar programs.
 * `bin-android` - Contains the Android entry point (`Main.cpp`) and CMake configuration for Android builds. Nothing else in this folder needs touching.
 * `bin-windows` - Contains `Main.cpp` for Windows app.
 * `cmake` - Contains utility CMake files.
 * `lib` - Contains the entire code of the application.
 * `tests` - Contains unit testing source codes.

## Documentation

For additional guides (application icons, APK signing, UI), see the [documentation index](docs/Readme.md).

### Customizing template

Start with `cmake/vars.cmake` file. Change the project name variable (affects name of the Windows solution, name of the app and name of the build target in the solution).

You can toy with other project names and compilation flags, but the default should work well.

If you plan to deploy on Android, change the value of `ANDROID_ORG` as well.

### Propagating CMake variables into native code

If you need to reference certain CMake variable values in native code, add them to `lib/include/misc/CMakeVars.hpp.in`. During configuration, this file is generated as `lib/include/misc/CMakeVars.hpp` and you can include it in code via `#include <misc/CMakeVars.hpp>`.

## Building for Windows

### Dependencies

* CMake v4.4.0
* C++23-supporting compiler:
  * Visual Studio 2022 (v17.12+) with platform toolset v143 and CMake Tools installed
  * OR
  * Clang (UCRT) v18+ and Ninja
* Optional: NSIS v3+ (for packagin)

### Configuration & compilation

The simplest option is just opening the repo in the IDE of your choice (tested in Visual Studio Code and MSVC). This project has CMakePresets.json and sane IDEs pick it up and know what to do about it. For manual compilation from clone to installer:

```sh
cmake --preset msvc -D USE_NSIS=ON
cmake --build --preset msvc-release
ctest --preset msvc -C Release
cpack --preset msvc-release
```

## Building for Android

### Dependencies

* Java SDK 11
* Android NDK
* CMake v3.28.1+
* Gradle is fetched automatically through gradlew

### Setup

Configure cmake:

```sh
cmake -B _build . -D BUILD_ANDROID=ON
```

After that you can open the `_build` folder as a project in Android Studio and continue from there. Or you can directly invoke Gradle and build from the command line:

```sh
gradlew build
cpack
```

### Signing APKs

The `Release-Android` pipeline is capable of automatically signing the release APKs for you, provided you have appropriate secrets defined for this repo. Read [this guide](docs/ApkSigning.md) for more details.

## Building for Ubuntu

The supported compiler is Clang 18 (and presumably anything newer will work). For required apt packages, refer to the [CI file](.github/workflows/ci-ubuntu.yml). Note that the default `clang` usually refers to something older and Clang installed manually via `llvm.sh` creates symlink such as `clang++-18`. If this is the case for you, you need to set the environment variable `CLANG_SUFFIX` to `-<yourversion>`. In case of `clang++-18`, it would be `-18`. This is a workaround for CMakePresets.json so I don't need to make a preset for every single compiler version.

```sh
cmake --preset clang
cmake --build --preset build-clang[-release]
```

## Who's using dgm-template?

 * [Rend](https://nerudaj.itch.io/Rend) - Retro arena FPS
 * [MagRider](https://nerudaj.itch.io/MagRider) - Magnetic platformer
 * [Mansion Malevolence](https://nerudaj.itch.io/MansionMalevolence) - Resident Evil demaked into a solitaire card game
 * [Rend: Infestation](https://nerudaj.itch.io/rend-infestation) - Top-down twin-stick shooter in the vein of Alien Shooter 2

## Known issues

* TGUI seems to incorrectly compute offsets on Android. For example textured menu backgrounds are cropped at 50% height. Positions of containers in Options menu are shifted to right, which doesn't happen on Windows, etc.
* Graphic assets bigger than 1024 px in a single dimension will make unit tests in CI fail, since there are some sanity tests that are loading resources and the build agents don't have enough VRAM.
* On Ubuntu, font/container sizes are hardcoded values, instead of being polled from system properties like on Android or Windows. PRs implementing this are welcome.
* On Ubuntu, current working directory is used for storing settings/save data. It should point to some temp directory. PRs implementing this are welcome.
