You need to have [CMake][] and [Emscripten][] installed and your Emscripten environment set up. Alternatively, you can use the [official Docker image `emscripten/emsdk`][Emscripten Docker]. These instructions are for the latest toolchain version as of the time of writing (3.1.31).

1. Clone the project and make a build folder.
   ```
   $ git clone git@github.com:Fraunhofer-IIS/mpeghdec.git
   $ mkdir build_wasm
   ```
2. Configure the project using the `emcmake` tool and CMake.
   ```
   $ emcmake cmake -S mpeghdec -B build_wasm -DCMAKE_BUILD_TYPE=Release
   ```
   It is possible that the linker flag `-sNODERAWFS=1` has to be set in order to enable file-access for executables. This can be achieved with the variable [`CMAKE_EXE_LINKER_FLAGS`][CMAKE_EXE_LINKER_FLAGS]. Furthermore, on newer versions of Emscripten, it might be needed to set the executable stack size with the linker flags `-sSTACK_SIZE=524288 -sALLOW_MEMORY_GROWTH`. The linker flags should not be needed if you are just interested in building the libraries.
3. Build the project.
   ```
   $ cmake --build build_wasm
   ```
   The _build_wasm/bin_ folder should now contain a pair of files `mpeghDecoder.(js|wasm)`. The `.wasm` file contains the actual compiled decoder code, the `.js` file contains some JavaScript loader code for multiple environments.
4. To run the project, run the `.js` file with Node and pass [arguments as usual](../Command-line-reference).
   ```
   $ node build_wasm/bin/mpeghDecoder.js -if <path_to_infile> -of <path_to_outfile>
   ```
   Tested with Node version 14.18.2. This should be available in your Emscripten environment automatically.

[CMake]: https://cmake.org/
[Emscripten]: https://emscripten.org/docs/getting_started/downloads.html
[Emscripten Docker]: https://hub.docker.com/r/emscripten/emsdk
[CMAKE_EXE_LINKER_FLAGS]: https://cmake.org/cmake/help/latest/variable/CMAKE_EXE_LINKER_FLAGS.html
