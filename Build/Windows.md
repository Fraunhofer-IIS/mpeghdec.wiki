You need to have [CMake][] and at least the [Visual Studio Build Tools][] installed. Optionally, you can use the full installation of [Visual Studio][], which includes the needed build tools.

1. Clone the project and make a build folder.
   ```
   $ git clone git@github.com:Fraunhofer-IIS/mpeghdec.git
   $ mkdir -p build_windows
   ```
2. Configure the project using CMake.
   ```
   $ cmake -S mpeghdec -B build_windows
   ```
   If you have multiple versions of Visual Studio installed, you can use the [`-G`][CMake G] option to select the wanted [Visual Studio version as a generator][CMake Generators VS] and the [`-A`][CMake A] option for the architecture.
3. Build the project.
   ```
   $ cmake --build build_windows --config Release
   ```
   The _build/_ folder should, dependent on the set configuration, now contain:
     - _lib/Release_ subfolder with the built project libraries
     - _bin/Release_ subfolder with the built project binaries (e.g. example programs)
     - _doc/Release_ subfolder with the generated Doxygen documentation
     
     
    Change the [`--config`][CMake config] option if needed.

If you need to build with a specific setting for the MSVC runtime library, please set the [`CMAKE_MSVC_RUNTIME_LIBRARY`][CMAKE_MSVC_RUNTIME_LIBRARY] cache variable in step 2.

If you have the full Visual Studio IDE installed, you can open the generated solution file after step 2 to view, edit and run the program within the IDE.

[CMake]: https://cmake.org/
[Visual Studio]: https://visualstudio.microsoft.com/vs/
[Visual Studio Build Tools]: https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022
[CMake G]: https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-G
[CMake A]: https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-A
[CMake config]: https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-build-config
[CMake Generators VS]: https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#visual-studio-generators
[CMAKE_MSVC_RUNTIME_LIBRARY]: https://cmake.org/cmake/help/latest/variable/CMAKE_MSVC_RUNTIME_LIBRARY.html
