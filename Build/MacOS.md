You need to have [CMake][] and [Xcode][] installed.

1. Clone the project and make a build folder.
   ```
   $ git clone git@github.com:Fraunhofer-IIS/mpeghdec.git
   $ mkdir -p build_macos
   ```
2. Configure the project using CMake.
   ```
   $ cmake -S mpeghdec -B build_macos -G Xcode -DCMAKE_TOOLCHAIN_FILE=<path/to/toolchain-file.cmake>
   ```
   Use a [toolchain file](#toolchain-files) and set the path to it correctly.
3. Build the project.
   ```
   $ cmake --build build_macos --config Release
   ```
   The _build/_ folder should, dependent on the set configuration, now contain:
     - _lib/_ subfolder with the built project libraries
     - _bin/_ subfolder with the built project binaries (e.g. example programs)
     - _doc/_ subfolder with the generated Doxygen documentation
     

## Toolchain files
The parameter [`CMAKE_TOOLCHAIN_FILE`][CMAKE_TOOLCHAIN_FILE] is added in step 2 of the build instructions above and should point to a file containing a toolchain description. You can find more information on that topic [here](Toolchains).

We recommend using one of the following toolchain files:

- [macos_clang_arm64.cmake](Toolchains/macos_clang_arm64.cmake)
- [macos_clang_x86_64.cmake](Toolchains/macos_clang_x86_64.cmake)

[CMake]: https://cmake.org/
[Xcode]: https://apps.apple.com/de/app/xcode/id497799835
[CMAKE_TOOLCHAIN_FILE]: https://cmake.org/cmake/help/latest/variable/CMAKE_TOOLCHAIN_FILE.html
