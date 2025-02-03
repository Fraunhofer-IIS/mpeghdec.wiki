
# About

The [**mpeghdec**](https://github.com/Fraunhofer-IIS/mpeghdec) repository provides a command-line program as an example for MPEG-H UI manager handling implementation.

The example program:

- takes an MP4 file, containing an MPEG-H audio track, as input and extracts the MPEG-H Audio frames from MP4 file format (using the [**mmtisobmff**](https://github.com/Fraunhofer-IIS/mmtisobmff) project)
- processes each extracted MPEG-H Audio frame with the MPEG-H UI manager component:
  - to extract and print the Audio Scene Configuration (AudioSceneConfiguration XML message) → see [MPEG-H UI manager XML format ](MPEG-H-UI-manager-XML-format)definition
  - \[optional\] to store the AudioSceneConfiguration XML message to a file (see _`xmlSceneState`_ option)
  - \[optional\] to insert the User Interactions (ActionEvent XML messages as defined in [MPEG-H UI manager XML format ](MPEG-H-UI-manager-XML-format)) based on the input interactivity script (see _`script`_ option)
- stores the processed MPEG-H Audio frames (incl. the MPEG-H UI packets) into an MP4 file
  - \[optional\] shows handling for the persistence cache (see _`persistFile`_ option)

<img src="img_uim_example.png" width="70%">

# How to build

To build the MPEG-H UI manager command-line example program set `mpeghdec_BUILD_BINARIES` variable while configuring the project using CMake :

```plaintext
$ cmake -S mpeghdec -B build -DCMAKE_BUILD_TYPE=Release -Dmpeghdec_BUILD_BINARIES=ON
```

Read [build instructions](Build-instructions) to learn how to configure and build the project

If build process is successfully finished, the MPEG-H decoder command-line tool **mpeghUiManager** can be found:

- in the _build/bin_ folder
- in the _build/bin/Release_ folder on Windows

# Usage

```plaintext
$ build/bin/mpeghUiManager -if <path to input file> -of <path to output file> [options]
```

<dl>
<dt>

**-if \<path to input file\>**

</dt>
<dd>

\<path to input file\> : relative or absolute path to an input MP4 file containing an MPEG-H audio track (MHM1 format) to decode.
</dd>
<dt>

**-of \<path to output file\>**

</dt>
<dd>

\<path to output file\> : relative or absolute path to the output MP4 file which will contain the processed MPEG-H data.
</dd>
</dl>

Options are:

<dl>
<dt>

**-script \<path to interactivity script\>**

</dt>
<dd>

\<path to interactivity script\> : if provided the mpeghUiManager will apply the ActionEvent messages defined by this script. See below the definition of the interactivity script.
</dd>
<dt>

**-xmlSceneState \<path to output file\>**

</dt>
<dd>

\<path to output file\> : relative or absolute path to an output file which will contain the extracted AudioSceneConfiguration XML message, in the format '[&lt;frame number&gt;] &lt;Audio Scene XML&gt;' where &lt;frame number&gt; is the frame number at which the &lt;Audio Scene XML&gt; is first applied.

</dd>
<dt>

**-persistFile \<path to persistence file\>**

</dt>
<dd>

\<path to persistence file\> : relative or absolute path to a file which will be used by mpeghUiManager to load and store the persistence cache of the MPEG-H UI manager.
</dd>
<dd>NOTE: The contents of this file influence the UI manager behavior.</dd>
</dl>

# Interactivity script

The interactivity script will be used by the **mpeghUiManager** example program to simulate user interactions.

Each line of the interactivity script contains:

- either <mark>_\<Sleep Frame="X"\>_</mark>
  - defining at which MPEG-H Audio frame number X the **mpeghUiManager** will apply the following ActionEvent XML message(s)
- or predefined ActionEvent XML message(s) as defined in [MPEG-H UI manager XML format](MPEG-H-UI-manager-XML-format)

## Example

```plaintext
<ActionEvent uuid="00000000-0000-0000-0000-000000000000" version="11.0" actionType="70" paramText="ger" paramInt="0" />
<Sleep Frame="100">
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="30" paramInt="3" />
<Sleep Frame="130">
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="41" paramInt="1" paramFloat="-6.0" />
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="42" paramInt="2" paramFloat="160.0" />
```

In this interactivity script example the **mpeghUiManager** will:

- apply the action event command at line #&#x2060;1 before processing the first MPEG-H Audio frame
  - this action event command will set the preferred audio language in MPEG-H UI manager to German language
- skip 100 MPEG-H Audio frames before to apply the action event command at line #&#x2060;3
  - the action event in line #&#x2060;3 will select the preset defined by preset ID 3
- skip the next 30 MPEG-H Audio frames before applying the lines #&#x2060;5 and #&#x2060;6
  - the action event in line #&#x2060;5 will set the prominence level of an audio element with ID 1 to -6 dB
  - the action event in line #&#x2060;6 will set the azimuth position of an audio element with ID 2 to 160°

# Testing

To test the MPEG-H UI manager handling with the provided command-line program example or with your own implementation please use test material from the [test content repository](https://github.com/Fraunhofer-IIS/mpegh-test-content).

Additionally you can:

- visit [www.mpegh.com](https://mpegh.com/) to get further test material and information about [Fraunhofer MPEG-H trademark program](https://mpegh.com/trademark/) .
- create your own test content using the [MPEG-H Authoring Suite](https://www.iis.fraunhofer.de/en/ff/amm/dl/software/mas.html).

Example to test MPEG-H UI manager handling for the file provided in [test content repository](https://github.com/Fraunhofer-IIS/mpegh-test-content):

```plaintext
$ build/bin/mpeghUiManager -if TRI_Fileset_17_514H_D1_D2_D3_O1_24bit2160p50.audio.mp4 -of out.mp4 -script action_event_test_script.txt
```

Example above:

- takes the TRI_Fileset_17_514H_D1_D2_D3_O1_24bit2160p50.audio.mp4 test item as input
- takes the interactivity script from action_event_test_script.txt file download the example script [here](action_event_test_script.txt)
- writes the processed MPEG-H Audio bitstream, now containing inserted MPEG-H UI packets, into out.mp4 file

NOTE: use the MPEG-H decoder command-line example program [**mpeghDecoder**](MPEG-H-decoder-example) to decode input and output files to verify the applied MPEG-H interactivity

# Remarks

* Only the first MPEG-H Audio track (MHM1 format) will be processed, other MPEG-H Audio tracks will be ignored/skipped.
* Other tracks than MPEG-H Audio track (MHM1 format) will be ignored/skipped.
