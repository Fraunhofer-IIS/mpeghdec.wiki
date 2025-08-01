# About
The **[mpeghdec][]** repository provides a command-line program as an example for MPEG-H decoding implementation. 

The example program:
- takes an MP4 file, containing an MPEG-H audio track, as input and extracts the MPEG-H Audio frames from MP4 file format (using the **[mmtisobmff][]** project).
- decodes the extracted MPEG-H Audio frames to the PCM format according to the desired [target speaker layout](MPEG-H-decoder-target-layouts) and optionally sets [DRC and loudness decoding parameters](MPEG-H-decoder-parameters).
- stores the decoded PCM data into a WAV file.
- optionally includes the same UI manager related interfaces as the stand-alone [MPEG H UI manager example](MPEG-H-UI-manager-example)

<img src="img_mpeghDecoder.png" width="70%">

# How to build

To build the MPEG-H decoder command-line example program set `mpeghdec_BUILD_BINARIES` variable while configuring the project using CMake :
  ```
  $ cmake -S mpeghdec -B build -DCMAKE_BUILD_TYPE=Release -Dmpeghdec_BUILD_BINARIES=ON
  ```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If the build process is successfully finished, the MPEG-H decoder command-line tool **mpeghDecoder** can be found:
- in the _build/bin_ folder
- in the _build/bin/Release_ folder on Windows

# Usage
  ```
  $ build/bin/mpeghDecoder [options] -if <path to input file> -of <path to output file> [-bsof <path to bitstream output file>]
  ```

<dl>
  <dt><strong>-if &lt;path to input file&gt;</strong></dt>
  <dd>relative or absolute path to an input MP4 file containing an MPEG-H audio track (in MHM1 or MHA1 format) to decode.</dd>
  <dt><strong>-of &lt;path to output file&gt;</strong></dt>
  <dd>relative or absolute path to an output WAV file which will contain the decoded PCM data.</dd>
  <dt><strong>-bsof &lt;path to bitstream output file&gt;</strong></dt>
  <dd>relative or absolute path to the output MP4 file which will contain the processed MPEG-H data</dd>
</dl>

Options are:
<dl>
  <dt><strong>-tl &lt;idx&gt;</strong></dt>
  <dd>&lt;idx&gt; : CICP index of the desired <a href="MPEG-H-decoder-target-layouts#loudspeaker-cicp-index-table">target layout</a> (default: 6).</dd>

  <dt><strong>-rl &lt;level&gt;</strong></dt>
  <dd>&lt;level&gt; : DRC target loudness (<a href="MPEG-H-decoder-parameters#target-reference-level">reference level</a>) in steps of -0.25 LU using values [40..127].</dd>

  <dt><strong>-dse &lt;effect type&gt;</strong></dt>
  <dd>&lt;effect type&gt; : MPEG-D DRC <a href="MPEG-H-decoder-parameters#drc-effect-type">effect type</a> request, e.g.: 0 = None (default), 6 = General.</dd>

  <dt><strong>-db &lt;scale factor&gt;</strong></dt>
  <dd>&lt;scale factor&gt; : DRC <a href="MPEG-H-decoder-parameters#drc-boost-factor">boost scale factor</a>, where 0 is no boost and 127 is max boost.</dd>

  <dt><strong>-dc &lt;scale factor&gt;</strong></dt>
  <dd>&lt;scale factor&gt; : DRC <a href="MPEG-H-decoder-parameters#drc-attenuation-factor">attenuation scale factor</a>, where 0 is no compression and 127 is max compression.</dd>

  <dt><strong>-dam &lt;album mode&gt;</strong></dt>
  <dd>&lt;album mode&gt; : MPEG-D DRC <a href="MPEG-H-decoder-parameters#album-mode">album mode</a>, 0: disabled (default), 1: enabled.</dd>

  <dt><strong>-y &lt;sample number&gt;</strong></dt>
  <dd>&lt;sample number&gt; : start decoding at ISOBMFF/MP4 sample number.</dd>
  <dd>   NOTE: The decoding will start at the nearest sync sample!</dd>

  <dt><strong>-z &lt;sample number&gt;</strong></dt>
  <dd>&lt;sample number&gt; : stop decoding at the provided ISOBMFF/MP4 sample number.</dd>

  <dt><strong>-sf &lt;sample number&gt;</strong></dt>
  <dd>&lt;sample number&gt; : seek in the bitstream from the provided sample number to the ISOBMFF/MP4  sample number provided with '-st'.</dd>
  <dd>   NOTE: '-st' must be set!</ddd>
  
  <dt><strong>-st &lt;sample number&gt;</strong></dt>
  <dd>&lt;sample number&gt; : seek in the bitstream from the ISOBMFF/MP4 sample number provided with '-sf' to the provided ISOBMFF/MP4 sample number.</dd>
  <dd>   NOTE: '-sf' must be set!</ddd>

  <dt><strong>-script &lt;script file&gt;</strong></dt>
  <dd>&lt;script file&gt; : This file contains a list of XML ActionEvent tags with support for an additional
         	  '&lt;Sleep Frame="&lt;frame count&gt;" /&gt;' tag allowing to delay the successive ActionEvents by the given &lt;frame count&gt; of frames.</dd>

  <dt><strong>-xmlSceneState &lt;state file&gt;</strong></dt>
  <dd>&lt;state file&gt; : This file will contain a list of entries for every audio scene change, in the format '[&lt;frame number&gt;] &lt;Audio Scene XML&gt;' where &lt;frame number&gt; is the frame number at
         	  which the &lt;Audio Scene XML&gt; is first applied.</dd>

  <dt><strong>-persistFile &lt;persistency file&gt;</strong></dt>
  <dd>&lt;persistency file&gt; : Binary file to read/write UI persistency data from/to.</dd>
  <dd>NOTE: The contents of this file influence the UI manager behavior.</dd>

  <dt><strong>-h</strong></dt>
  <dd>show help.</dd>
</dl>

# Testing

To test MPEG-H decoding with the provided command-line program example or with your own implementation please use test material from the [test content repository][testcontent].

Additionally you can:
- visit [www.mpegh.com][mpegh] to get further test material and information about [Fraunhofer MPEG-H trademark program][trademark] .
- create your own test content using the [MPEG-H Authoring Suite][mas].

Example to test MPEG-H decoding for files provided in [test content repository][testcontent]:
  ```
  $ build/bin/mpeghDecoder -tl 19 -if TRI_Fileset_17_514H_D1_D2_D3_O1_24bit2160p50.audio.mp4 -of out.wav
  ```
Example above:
- takes the _TRI_Fileset_17_514H_D1_D2_D3_O1_24bit2160p50.audio.mp4_ test item as input.
  - This MPEG-H test item contains:
    - 5.1+4 channel bed
    - 3 dialogue objects
    - 1 dynamic object
    - 3 presets
- sets the output target layout to CICP 19 which maps to 7.1+4 speaker layout as defined in [supported MPEG-H decoder target layout table](MPEG-H-decoder-target-layouts#loudspeaker-cicp-index-table).
- writes the decoded PCM data to _out.wav_ file.

# Remarks
- The default output format written is 24-bit signed int PCM WAV (library outputs 32-bit signed int).
- Only the first MPEG-H Audio track will be processed, other MPEG-H Audio tracks will be ignored/skipped.
- Other tracks than MPEG-H Audio track will be ignored/skipped.

[mpegh]: https://mpegh.com/
[mpeghdec]: https://github.com/Fraunhofer-IIS/mpeghdec
[mmtisobmff]: https://github.com/Fraunhofer-IIS/mmtisobmff
[testcontent]: https://github.com/Fraunhofer-IIS/mpegh-test-content
[trademark]: https://mpegh.com/trademark/
[mas]: https://www.iis.fraunhofer.de/en/ff/amm/dl/software/mas.html
