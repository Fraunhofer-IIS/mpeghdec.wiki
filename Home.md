
# Introduction
The Fraunhofer MPEG-H decoder (**mpeghdec**) is a C/C++ implementation of the MPEG-H Audio standard as defined in [ISO/IEC 23008-3:2022](https://www.iso.org/standard/83525.html). MPEG-H Audio is the Next Generation Audio (NGA) codec for personalized and immersive sound. Please visit [www.mpegh.com](https://mpegh.com) to learn more about the MPEG-H Audio.

The **mpeghdec** software implementation provides 2 modules for the integration of MPEG-H Audio in consumer devices / consumer software:
- MPEG-H decoder
- MPEG-H UI manager

![mpeghdec_overview](mpeghdec_overview.png)

The MPEG-H decoder module, exposed by the [include/mpeghdecoder.h](https://github.com/Fraunhofer-IIS/mpeghdec/blob/main/include/mpeghdecoder.h) API, is used to decode the MPEG-H Audio bitstream. The decoding can be performed to one of the [supported MPEG-H Decoder Target Layouts](DecoderTargetLayouts) and depends on a set of [MPEG-H decoder parameters](MPEG-H-decoder-parameters).

| IMPORTANT |
|-----------|
| Please make sure to adapt the default target loudness and DRC effect type parameters according to the [applicable device class](MPEG-H-decoder-parameters#recommendation-on-default-values-for-mpeg-h-decoder-parameters). |

The MPEG-H UI manager module, exposed by the [include/detachedUIManager.h](https://github.com/Fraunhofer-IIS/mpeghdec/blob/main/include/detachedUIManager.h) API, is used to implement MPEG-H interactivity handling. To learn about MPEG-H interactivity, please visit the following resources:

- [MPEG-H UI manager](MPEG-H-UI-Manager)
- [MPEG-H UI manager XML format](MPEG-H-UI-Manager-XML-format)

# Supported features
| MPEG-H Audio Profile | MPEG-H Audio Level |
| ------ | ------ |
| Baseline|Level 4|

# Supported architectures
**mpeghdec** is built and tested using the following architectures and toolchains:

<table>
  <tr>
    <th align="center" valign="center"><strong></strong></th>
    <th align="center" valign="center"><strong></strong>Architecture</th>
    <th align="center" valign="center"><strong></strong>Toolchain</th>
  </tr>
  <tr>
    <td><strong>Windows</strong></td>
    <td>
        x86<br />
        x86_64
    </td>
    <td>
        VS2019<br />
        VS2017
    </td>
  </tr>
  <tr>
    <td><strong>macOS</strong></td>
    <td>
        x86_64<br />
        arm64
    </td>
    <td>
        apple-clang 12.0.5 (Intel)<br />
        apple-clang 13.1.6 (ARM)
    </td>
  </tr>
  <tr>
    <td><strong>Linux</br>(Ubuntu 22.04)</strong></td>
    <td>
        x86<br />
        x86_64<br />
        RISC-V
    </td>
    <td>
        clang 14.0.0
    </td>
  </tr>
  <tr>
    <td><strong>Linux</br>(Debian 11)</strong></td>
    <td>
        x86<br />
        x86_64<br />
        arm32v7<br />
        arm64
    </td>
    <td>
        clang 11.0.1<br />
        gcc 10.2.1
    </td>
  </tr>
  <tr>
    <td><strong>Android</strong></td>
    <td>
        x86<br />
        x86_64<br />
        arm32v7<br />
        arm64
    </td>
    <td>
        clang 14.0.0
    </td>
  </tr>
  <tr>
    <td><strong>iOS</strong></td>
    <td>
        x86_64<br />
        arm64
    </td>
    <td>
        apple-clang 12.0.5
    </td>
  </tr>
  <tr>
    <td><strong>Browser<br />(emscripten)</strong></td>
    <td>
        WASM
    </td>
    <td>
        emcc 3.1.33
    </td>
  </tr>
</table>

Support for further platforms and architectures can be requested directly from [Fraunhofer IIS](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html).

# Build instructions

See [build instructions](Build).

# Command-line example programs

The **mpeghdec** provides the following command-line-based example programs:

- [MPEG-H decoder](mpeghDecoder)
- [MPEG-H UI manager](mpeghUiManager)
 
# Contributing
Contributions may be done through a pull request to the upstream repository.

- Create a fork based on the latest master branch
- Apply changes to the fork
- Add the author names to [AUTHORS.md](https://github.com/Fraunhofer-IIS/mpeghdec/blob/main/AUTHORS.md)
- Create a pull request to the upstream repository. The request must contain a detailed description of its purpose 

# Links
- [www.mpegh.com](https://mpegh.com)
- [Fraunhofer IIS MPEG-H Audio](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html)

# License

Please see the [LICENSE.txt](https://github.com/Fraunhofer-IIS/mpeghdec/blob/main/LICENSE.txt) file for the terms of use that apply to the software in this repository.

Fraunhofer supports the development of MPEG-H products and services by offering additional software, documentation, and technical advice. In addition, it operates the MPEG-H Trademark Program to ease interoperability testing of end-products. Please visit [www.mpegh.com](https://mpegh.com) for more information.

For more information, please contact amm-info@iis.fraunhofer.de
