You need to have [CMake][] and the [Android NDK][NDK] installed.

1. Clone the project and make a build folder.
   ```
   $ git clone git@github.com:Fraunhofer-IIS/mpeghdec.git
   $ mkdir -p build_android
   ```
2. Configure the project using CMake.
   ```
   $ cmake -S mpeghdec -B build_android -DCMAKE_TOOLCHAIN_FILE=<ndk_path>/build/cmake/android.toolchain.cmake -DANDROID_FORCE_ARM_BUILD=ON -DCMAKE_BUILD_TYPE=Release
   ```
   Use a [toolchain file](#toolchain-files) and set the path to it correctly.
3. Build the project.
   ```
   $ cmake --build build_android
   ```
   The _build/_ folder should, dependent on the set configuration, now contain:
     - _lib/_ subfolder with the built project libraries
     - _bin/_ subfolder with the built project binaries (e.g. example programs)
     - _doc/_ subfolder with the generated Doxygen documentation
     

## Toolchain files
The parameter [`CMAKE_TOOLCHAIN_FILE`][CMAKE_TOOLCHAIN_FILE] is added in step 2 of the build instructions above and should point to a file containing a toolchain description. You can find more information on that topic [here](Toolchains).

We do not provide any toolchain files for Android builds, as the [Android NDK][NDK] ships with its own cross-compilation toolchain and toolchain file. It is located in _&lt;ndk_path&gt;/build/cmake/android.toolchain.cmake_, where _&lt;ndk_path&gt;_ is the install location of the Android NDK. The build configuration can be further controlled by setting the cache variables [`ANDROID_PLATFORM`][ANDROID_PLATFORM], [`ANDROID_ABI`][ANDROID_ABI] and [`ANDROID_STL`][ANDROID_STL] using the [`-D`][CMake D] option.


[CMake]: https://cmake.org/
[NDK]: https://developer.android.com/ndk
[CMake D]: https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-D
[CMAKE_TOOLCHAIN_FILE]: https://cmake.org/cmake/help/latest/variable/CMAKE_TOOLCHAIN_FILE.html
[toolchain files]: https://cmake.org/cmake/help/book/mastering-cmake/chapter/Cross%20Compiling%20With%20CMake.html
[ANDROID_PLATFORM]: https://developer.android.com/ndk/guides/cmake#android_platform
[ANDROID_ABI]: https://developer.android.com/ndk/guides/cmake#android_abi
[ANDROID_STL]: https://developer.android.com/ndk/guides/cmake#android_stl
