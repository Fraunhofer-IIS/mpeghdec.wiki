
## General configuration
The build generally requires [CMake][] (at least version 3.16) and a suitable toolchain to be installed on your system.

Independent of the build target, you can configure the build with the following CMake variables:
- `mpeghdec_BUILD_BINARIES`: a Boolean variable that controls if the executables in the _demo_ folder are built. The default value is `OFF`.
- `mpeghdec_BUILD_DOC`: a Boolean variable that controls if the Doxygen documentation in the _doc_ folder is built. The documentation is generated from the comments in the source files and requires [Doxygen][] to be installed. The default value is `OFF`.
- `mpeghdec_SYMBOL_PREFIX`: controls whether internal symbols are prefixed to avoid name collisions when statically linking alongside libfdk-aac. Default: `ON`. Set to `OFF` only if libfdk-aac is not in the same binary. Added in r4.0.1.
- `CMAKE_BUILD_TYPE`: a [standard CMake variable][CMAKE_BUILD_TYPE] controlling optimization level and debug symbols. It is recommended to always set this to `Release`, unless you are doing development on the software.

## Native build
These are basic build instructions. For further information on your specific platform, visit the [target-specific build pages](#target-specific-build-instructions).

1. Clone the project and make a build folder.
   ```
   $ git clone git@github.com:Fraunhofer-IIS/mpeghdec.git
   $ mkdir -p build
   ```
2. Configure the project using CMake.
   ```
   $ cmake -S mpeghdec -B build -DCMAKE_BUILD_TYPE=Release
   ```
3. Build the project.
   ```
   $ cmake --build build --config Release
   ```
   The _build/_ folder should, dependent on the set configuration, now contain:
     - _lib/_ subfolder with the built project libraries
     - _bin/_ subfolder with the built project binaries (e.g. example programs)
     - _doc/_ subfolder with the generated Doxygen documentation

     NOTE: on Windows the output subfolder will additionally contain _Release_ or _Debug_ subfolder.

## Target-specific build instructions

We provide more detailed build instructions for the following platforms.
- [Windows](Build-instructions-for-Windows)
- [MacOS](Build-instructions-for-MacOS)
- [Linux](Build-instructions-for-Linux)
- [Android](Build-instructions-for-Android)
- [iOS](Build-instructions-for-iOS)

For some platforms, we provide starter toolchain files. You can find more info [here](Toolchains). Further cross-compilation with specific toolchains can be achieved by providing your own [toolchain files][].


[CMake]: https://cmake.org/
[Doxygen]: https://www.doxygen.nl/
[CMAKE_BUILD_TYPE]: https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html
[toolchain files]: https://cmake.org/cmake/help/book/mastering-cmake/chapter/Cross%20Compiling%20With%20CMake.html
