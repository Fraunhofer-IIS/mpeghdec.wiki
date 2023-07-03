You need to have [CMake][] installed, a generator (e.g. [GNU Make][] or [Ninja][]), and a toolchain (e.g. [GCC][] or [Clang][]). For installation instructions, consult the documentation of your distribution's package manager.

1. Clone the project and make a build folder.
   ```
   $ git clone git@github.com:Fraunhofer-IIS/mpeghdec.git
   $ mkdir -p build_linux
   ```
2. Configure the project using CMake.
   ```
   $ cmake -S mpeghdec -B build_linux -DCMAKE_TOOLCHAIN_FILE=<path/to/toolchain-file.cmake> -DCMAKE_BUILD_TYPE=Release
   ```
   Use a [toolchain file](#toolchain-files) and set the path to it correctly. If you have multiple generators installed, you can use the [`-G`][CMake G] option to select the wanted [generator][CMake Generators CMD]
3. Build the project.
   ```
   $ cmake --build build_linux
   ```
   The _build/_ folder should, dependent on the set configuration, now contain:
     - _lib/_ subfolder with the built project libraries
     - _bin/_ subfolder with the built project binaries (e.g. example programs)
     - _doc/_ subfolder with the generated Doxygen documentation
     

## Toolchain files
The parameter [`CMAKE_TOOLCHAIN_FILE`][CMAKE_TOOLCHAIN_FILE] is added in step 2 of the build instructions above and should point to a file containing a toolchain description. You can find more information on that topic [here](Toolchains).

We recommend using one of the following toolchain files:

- [ubuntu_clang_x86_64.cmake](Toolchains/ubuntu_clang_x86_64.cmake)
- [debian_clang_x86_64.cmake](Toolchains/debian_clang_x86_64.cmake)
- [debian_gcc_x86_64.cmake](Toolchains/debian_gcc_x86_64.cmake)

[CMake]: https://cmake.org/
[GNU Make]: https://www.gnu.org/software/make/
[Ninja]: https://ninja-build.org/
[GCC]: https://gcc.gnu.org/
[Clang]: https://clang.llvm.org/
[CMake G]: https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-G
[CMake Generators CMD]: https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#command-line-build-tool-generators
[CMAKE_TOOLCHAIN_FILE]: https://cmake.org/cmake/help/latest/variable/CMAKE_TOOLCHAIN_FILE.html
