
# Glossary

<div>
<table>

<tr>
<td>

**Term**
</td>
<td>

**Explanation**
</td>
</tr>

<tr>
<td>ASI</td>
<td>Audio Scene Information; a technical term (AudioSceneInfo) related to MAE/Metadata Audio Elements. The term is described in chapter 15 (page 301 et seqq.) of the MPEG-H standard. An ASI will for example describe the audio objects available, including their properties.</td>
</tr>

<tr>
<td>MPEG-H</td>
<td>

ISO/IEC 23008 - High Efficiency Coding and Media Delivery in Heterogeneous Environments; formal title of a group of standards under development by the ISO/IEC Moving Picture Experts Group (MPEG) including but not limited to

* MPEG media transport
* High Efficiency Video Coding
* 3D Audio

This document refers to MPEG-H Part 3 whenever the "MPEG-H" word is used in this document.
</td>
</tr>

<tr>
<td>UI</td>
<td>User Interface</td>
</tr>

<tr>
<td>GUI</td>
<td>Graphical User Interface</td>
</tr>

<tr>
<td>XML</td>
<td>Extensible Markup Language</td>
</tr>

<tr>
<td>UUID</td>
<td>Universally Unique Identifier</td>
</tr>

<tr>
<td>DRC</td>
<td>Dynamic Range Control</td>
</tr>

</table>
</div>

# Introduction and scope of this specification

The MPEG-H audio standard provides a user side control of the decoded audio scene: MPEG-H interactivity. The MPEG-H interactivity allows the user to control the <span dir="">following</span> parts of the MPEG-H decoding process:

* Preset selection
* Selection of an audio object
* Prominence level control of an audio object
* Position control of an audio object
* Selection of preferred audio language
* Selection of preferred label language
* Selection of device category
* Selection of accessibility mode
* Selection of DRC effect/gains
* Selection of Album mode

To learn about the MPEG-H interactivity feature and MPEG-H UI manager component, please read the following documentations:

* MPEG-H interactivity background
* [MPEG-H UI manager][]

This document describes the XML based interface of the MPEG-H UI manager component.

# MPEG-H UI manager XML interface

The UI manager provides a simple two-way XML https://www.w3.org/XML/ interface:

* to describe the Audio Scene Configuration to be used for MPEG-H UI renderer implementation
* to describe the format of user settings, also called user interaction events
* to describe the format of the system settings
  * please note that the system settings and user settings share the same XML message format.

<img src="img_ui_xml_interface_overview.png" width="70%">

> NOTE: XML output message from MPEG-H UI manager called "AudioSceneConfig"

> NOTE: XML input message to MPEG-H UI manager called "ActionEvent"

# UUID (Content ID)

Both, AudioSceneConfig XML and ActionEvent XML messages, contain a mandatory @uuid attribute, describing the relation of the XML messages to an associated bitstream content (content ID).

All generated AudioSceneConfig XML messages will contain this attribute to allow the MPEG-H UI renderer implementation to uniquely address the corresponding ActionEvent messages.

The format of the @uuid attribute is based on [GUID][] type:

```xml
<xs:simpleType name="guid">
  <xs:restriction base="xs:string">
    <xs:pattern value="([0-9a-fA-F]){8}-([0-9a-fA-F]){4}-([0-9a-fA-F]){4}-([0-9a-fA-F]){4}-([0-9a-fA-F]){12}"/>
  </xs:restriction>
</xs:simpleType>
```

The MPEG-H UI manager generates the current content ID (@uuid attribute value) based on the content metadata (ASI ID) which uniquely defines a corresponding content. This metadata is generated during MPEG-H authoring.

The MPEG-H UI manager defines a special UUID (@uuid == 00000000-0000-0000-0000-000000000000) to be used in the ActionEvent XML message to set the MPEG-H UI manager system settings like the preferred audio language.

NOTE: the MPEG-H UI manager accepts only the ActionEvents messages with the same @uuid as the current processed content ID inside of MPEG-H UI manager context. All other ActionEvent messages, except system settings (@uuid == 00000000-0000-0000-0000-000000000000), will be interpreted as delayed delivered ActionEvent messages and will be ignored.

# ActionEvent XML message

The ActionEvent XML message can be used to trigger an interactivity related task in the MPEG-H UI manager:

* Preset selection
* Changing the prominence level / position of an audio element
* Selection of an audio element from an audio element switch group
* Changing the prominence level / position of an audio element switch group
* Selection whether an audio element or audio element switch group is muted
* Preferred audio language selection
* Preferred label language selection
* Device category selection
* Selection of accessibility mode
* Selection of a DRC effect
* Selection of an Album mode

The ActionEvent XML message has a simple structure:

```xml
<xs:element name="ActionEvent">
  <xs:complexType>
    <xs:attribute name="uuid" type="xs:ID" use="required"/>
    <xs:attribute name="version" use="required" fixed="11.0"/>
    <xs:attribute name="actionType" type="xs:int" use="required"/>
    <xs:attribute name="paramInt" type="xs:int"/>
    <xs:attribute name="paramFloat" type="xs:decimal"/>
    <xs:attribute name="paramText" type="xs:string"/>
    <xs:attribute name="paramBool" type="xs:boolean"/>
  </xs:complexType>
</xs:element>
```

<table>
<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>@uuid</td>
<td>

unique identifier (see ["UUID / Content ID"](#uuid-content-id))

</td>
</tr>
<tr>
<td>@version</td>
<td>version of XML interface</td>
</tr>
<tr>
<td>@actionType</td>
<td>desired UI manager command</td>
</tr>
<tr>
<td>@paramInt</td>
<td>optional integer parameter of an action request</td>
</tr>
<tr>
<td>@paramFloat</td>
<td>optional float parameter of an action request</td>
</tr>
<tr>
<td>@paramText</td>
<td>optional text parameter of an action request</td>
</tr>
<tr>
<td>@paramBool</td>
<td>optional boolean parameter of an action request</td>
</tr>
</table>

> NOTE: the @paramInt, @paramFloat, @paramText and @paramBool attributes are <span dir="">optional</span>. The appearance of these attributes depends on the corresponding @actionType command. See the table below

Following table defines all allowed MPEG-H UI manager commands:

<div>
<table>
<tr>
<td>

**Action type ID**
</td>
<td>

**Action type name**
</td>
<td>

**Is system setting?**
</td>
<td>

**Required parameters**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>0</td>
<td>IIS_UIM_CMD_RESET</td>
<td>yes</td>
<td>not required</td>
<td>

Request to reset the AudioScene XML configuration of the current bitstream to default state (see ["Reset"](#reset))

</td>
</tr>

<tr>
<td>10</td>
<td>IIS_UIM_CMD_DRC_SELECTED</td>
<td>yes</td>
<td>paramInt</td>
<td>

Selection of DRC effect (see ["Selection of DRC effect"](#selection-of-drc-effect))

</td>
</tr>

<tr>
<td>11</td>
<td>IIS_UIM_CMD_DRC_BOOST</td>
<td>yes</td>
<td>paramFloat</td>
<td>

Scaling factor for amplifying DRC gains (see ["Scaling of DRC gains"](#scaling-of-drc-gains))

</td>
</tr>

<tr>
<td>12</td>
<td>IIS_UIM_CMD_DRC_COMPRESS</td>
<td>yes</td>
<td>paramFloat</td>
<td>

Scaling factor for attenuating DRC gains (see ["Scaling of DRC gains"](#scaling-of-drc-gains))

</td>
</tr>

<tr>
<td>20</td>
<td>IIS_UIM_CMD_TARGET_LOUDNESS</td>
<td>yes</td>
<td>paramFloat</td>
<td>

Desired target loudness (see ["Device category selection"](#device-category-selection))

</td>
</tr>

<tr>
<td>21</td>
<td>IIS_UIM_CMD_ALBUM_MODE</td>
<td>yes</td>
<td>paramBool</td>
<td>

Selection of Album mode (see ["Selection of Album Mode"](#selection-of-album-mode))

</td>
</tr>

<tr>
<td>30</td>
<td>IIS_UIM_CMD_PRESET_SELECTED</td>
<td>yes</td>
<td>paramInt</td>
<td>

Preset selection (see ["AudioSceneConfig::Preset"](#audiosceneconfigpreset))

</td>
</tr>

<tr>
<td>31</td>
<td>IIS_UIM_CMD_ACCESSIBILITY_PREFERENCE</td>
<td>yes</td>
<td>paramInt</td>
<td>

Selection of accessibility mode (see ["Selection of accessibility mode"](#selection-of-accessibility-mode))

</td>
</tr>

<tr>
<td>40</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_MUTING_CHANGED</td>
<td>no</td>
<td> paramInt, paramBool</td>
<td>Muting of an audio element</td>
</tr>

<tr>
<td>41</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_PROMINENCE_LEVEL_CHANGED</td>
<td>no</td>
<td>paramInt, paramFloat</td>
<td>Prominence level change of an audio element</td>
</tr>

<tr>
<td>42</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_AZIMUTH_CHANGED</td>
<td>no</td>
<td>paramInt, paramFloat</td>
<td>Azimuth position change of an audio element</td>
</tr>

<tr>
<td>43</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_ELEVATION_CHANGED</td>
<td>no</td>
<td>paramInt, paramFloat</td>
<td>Elevation position change of an audio element</td>
</tr>

<tr>
<td>60</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_SELECTED</td>
<td>no</td>
<td>paramInt, paramFloat</td>
<td>Selection of an audio element from an audio element switch group</td>
</tr>

<tr>
<td>61</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_MUTING_CHANGED</td>
<td>no</td>
<td>paramInt, paramBool</td>
<td>Muting of an audio element switch group</td>
</tr>

<tr>
<td>62</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_PROMINENCE_LEVEL_CHANGED</td>
<td>no</td>
<td>paramInt, paramFloat</td>
<td>Prominence level change of an audio element switch group</td>
</tr>

<tr>
<td>63</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_AZIMUTH_CHANGED</td>
<td>no</td>
<td>paramInt, paramFloat</td>
<td>Azimuth position change of an audio element switch group</td>
</tr>

<tr>
<td>64</td>
<td>IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_ELEVATION_CHANGED</td>
<td>no</td>
<td>paramInt, paramFloat
</td>
<td>Elevation position change of an audio element switch group</td>
</tr>

<tr>
<td>70</td>
<td>IIS_UIM_CMD_AUDIO_LANGUAGE_SELECTED</td>
<td>yes</td>
<td>paramText, paramInt</td>
<td>Selection of preferred audio language</td>
</tr>

<tr>
<td>71</td>
<td>IIS_UIM_CMD_INTERFACE_LANGUAGE_SELECTED</td>
<td>yes</td>
<td>paramText, paramInt</td>
<td>Selection of preferred label language</td>
</tr>
<tr>
<td>90</td>
<td>IIS_UIM_CMD_SET_GUID</td>
<td></td>
<td>not required</td>
<td>Set unique identifier of the current content</td>
</tr>
</table>
</div>

> NOTE: Any ActionEvent XML message with an @actionType value, not defined in this table, will be ignored.

> NOTE: If the action type ID is marked as a system setting in the table above, the @uuid attribute value in the ActionEvent XML message must be set to 00000000-0000-0000-0000-000000000000

# AudioSceneConfig XML message

The AudioSceneConfig XML message contains all necessary information required for MPEG-H UI renderer implementation. The MPEG-H UI manager generates the AudioSceneConfig XML message from the processed MPEG-H bitstream (Audio Scene Information metadata).

The structure of the AudioSceneConfig XML message is presented in the following UML diagram:

![img_ui_xml_uml_v11.0.png](img_ui_xml_uml_v11.0.png)

The MPEG-H UI manager will provide an AudioSceneConfig XML message if:

* MPEG-H Audio bitstream will contain a new audio scene definition -> MPEG-H config change
* a preset is selected by the user -> this will trigger to generate a new AudioSceneConfig XML message, since the AudioSceneConfig XML message always reflects the current rendered audio scene which depends on the currently selected preset.
* IIS_UIM_CMD_RESET action event was triggered -> the audio scene will be reset to the default state
* preferred audio language was changed using the IIS_UIM_CMD_AUDIO_LANGUAGE_SELECTED action event
* preferred label language was changed using the IIS_UIM_CMD_INTERFACE_LANGUAGE_SELECTED action event.
  * NOTE: The new AudioSceneConfig XML message is not immediately available if the MPEG-H UI manager doesn't cache labels for all languages. In this case the new AudioSceneConfig XML message will be available as soon as the next ASI metadata (MHAS ASI packet) will be repeated in the bitstream.

## AudioSceneConfig root element

The AudioSceneConfig root element contains:

* list of available DRC effects
* description of available presets
* list of audio elements
* list of audio element switch groups

The AudioSceneConfig XML message structure of the first layer is defined as followed:

```xml
<xs:element name="AudioSceneConfig">
  <xs:annotation>
    <xs:documentation>audio scene content description</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence minOccurs="0" maxOccurs="1">
      <xs:element name="DRCInfo" type="DRCInfo"/>
      <xs:element name="presets">
        <xs:complexType>
          <xs:sequence>
            <xs:element name="preset" type="Preset" minOccurs="0" maxOccurs="unbounded"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
    <xs:attribute name="uuid" type="guid" use="required"/>
    <xs:attribute name="version" use="required" fixed="11.0"/>
    <xs:attribute name="configChanged" type="xs:boolean" use="required" />
  </xs:complexType>
</xs:element>
```

<div>
<table>
<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>@uuid</td>
<td>

unique ID (see ["UUID / Content ID"](#uuid-content-id))
shall be used in associated ActionEvent messages

</td>
</tr>

<tr>
<td>@version</td>
<td>version of XML interface</td>
</tr>

<tr>
<td>@configChanged</td>
<td>Indicates that a config change was recognized</td>
</tr>

<tr>
<td>DRCInfo</td>
<td>

List of available DRC effects (see ["Selection of DRC effect"](#selection-of-drc-effect))

</td>
</tr>

<tr>
<td>presets</td>
<td>

List of presets (see ["AudioSceneConfig::Preset"](#audiosceneconfigpreset))

</td>
</tr>

</table>
</div>

## Config change

If the MPEG-H UI manager recognizes a configuration change in the MPEG-H Audio bitstream, the MPEG-H UI manager generates an AudioSceneConfig XML message, containing _configChanged="true"_ parameter to indicate a new configuration. This can be used by the system to perform some customer-specific system setting logic.

XML example:

```xml
<AudioSceneConfig uuid="12345678-1234-1234-1234-123456789012" version="11.0" configChanged="true" />
```

> NOTE: An AudioSceneConfig XML message, containing _configChanged="true"_ parameter, does not contain a valid configuration. Only the _uuid_ attribute value shall be used if required.

## Label description

The MPEG-H UI manager XML interface provides two options to describe the labels to be presented in MPEG-H UI renderer:

* Custom label description
* Table based label description

### Custom label description

The "custom label" is a broadcaster-defined description for the labels.

The structure of the _description_ XML element is defined as followed:

```xml
<xs:complexType name="CustomDescriptor">
  <xs:sequence>
    <xs:element name="description" type="LocalizedString" maxOccurs="unbounded"/>
  </xs:sequence>
</xs:complexType>
<xs:simpleType name="ISO639-2_3-letter-code">
  <xs:restriction base="xs:string">
    <xs:pattern value="[a-z]{3}"/>
  </xs:restriction>
</xs:simpleType>
<xs:complexType name="LocalizedString">
  <xs:simpleContent>
    <xs:extension base="xs:string">
      <xs:attribute name="langCode" type="ISO639-2_3-letter-code" use="required"/>
      <xs:attribute name="isPreferred" type="xs:boolean"/>
    </xs:extension>
  </xs:simpleContent>
</xs:complexType>
```

Each preset element, audio element or audio element switch group can contain multi-lingual definitions for a custom label. The @langCode attribute of the "description" XML element defines the corresponding 3-letter language code ([iso639-2][]).

The MPEG-H UI manager allows the selection of a preferred language for the labels (see ["Preferred label language"](#preferred-label-language)). The optional @isPreferred attribute of the "description" XML element indicates that the description label is associated with the user-selected preferred language.

XML example:

```xml
...
<description langCode="eng" isPreferred="true">Stadium</description>
<description langCode="spa">Estadio</description>
<description langCode="ger">Stadion</description>
...
```

### Table-based label description

The table-based label description concept allows for a UI element to have an identifier referring to an entry of predefined description tables. This identifier can then be used in the MPEG-H UI renderer implementation, which may use the identifier and the table to generate a description in the local UI language, or group the UI elements based on their types.
This can be used in combination with the multi-lingual description concept, while the concrete UI implementation determines, how the final label will be generated.

#### Definition

All label description tables in AudioSceneConfig are based on the AudioSceneConfig::AbstractTable:

```xml
<xs:complexType name="AbstractTable">
  <xs:attribute name="code" use="required">
    <xs:simpleType>
      <xs:restriction base="xs:unsignedByte">
        <xs:minInclusive value="0"/>
        <xs:maxInclusive value="255"/>
      </xs:restriction>
    </xs:simpleType>
  </xs:attribute>
  <xs:attribute name="alias" type="xs:string"/>
</xs:complexType>
```

<div>
<table>
<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>code</td>
<td>table entry ID</td>
</tr>

<tr>
<td>alias</td>
<td>Optional human readable alias for the table entry ID</td>
</tr>

</table>
</div>

Additionally to the attributes defined by the AudioSceneConfig::AbstractTable type, each table also contains a fixed table name:

```xml
<xs:complexType name="SomeTable">
  <xs:complexContent>
    <xs:extension base="AbstractTable">
      <xs:attribute name="table" type="xs:string" use="required" fixed="SomeTable"/>
    </xs:extension>
  </xs:complexContent>
</xs:complexType>
```

An example of usage of a predefined table:

```xml
...
<someLabel table="SomeTable" code="5" >
...
```

MPEG-H UI manager XML format defines following tables:

* Content kind table
  * table = "ContentKindTable"
  * to indicate the type of the audio element or audio element switch group
* Preset kind table
  * table = "PresetTable"
  * e.g. to indicate the accessibility information of a preset
* Switch kind table
  * table ="SwitchKindTable"

#### ContentKindTable definition

This table is based on the MPEG-H mae_contentKind table<sup name="a1">[1](#f1)</sup>

<div>
<table>

<tr>
<td>

**Table code**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>0</td>
<td>undefined</td>
</tr>

<tr>
<td>1</td>
<td>complete main</td>
</tr>

<tr>
<td>2</td>
<td>dialogue</td>
</tr>

<tr>
<td>3</td>
<td>music</td>
</tr>

<tr>
<td>4</td>
<td>effect</td>
</tr>

<tr>
<td>5</td>
<td>mixed</td>
</tr>

<tr>
<td>6</td>
<td>LFE</td>
</tr>

<tr>
<td>7</td>
<td>voiceover</td>
</tr>

<tr>
<td>8</td>
<td>spokensubtitle</td>
</tr>

<tr>
<td>9</td>
<td>audiodescription/visually impaired</td>
</tr>

<tr>
<td>10</td>
<td>commentary</td>
</tr>

<tr>
<td>11</td>
<td>hearing impaired</td>
</tr>

<tr>
<td>12</td>
<td>emergency</td>
</tr>

<tr>
<td>13-255</td>
<td>

_Reserved for future use_
</td>
</tr>

</table>
</div>

#### PresetTable definition

This table is based on the MPEG-H mae_groupPresetKind table<sup name="a1">[1](#f1)</sup>

<div>
<table>

<tr>
<td>

**Table code**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>0</td>
<td>undefined</td>
</tr>

<tr>
<td>1</td>
<td>integrated TV loudspeaker</td>
</tr>

<tr>
<td>2</td>
<td>high quality loudspeaker</td>
</tr>

<tr>
<td>3</td>
<td>mobile speakers</td>
</tr>

<tr>
<td>4</td>
<td>mobile headphones</td>
</tr>

<tr>
<td>5</td>
<td>hearing impaired (light)</td>
</tr>

<tr>
<td>6</td>
<td>hearing impaired (heavy)</td>
</tr>

<tr>
<td>7</td>
<td>visually impaired / audio description</td>
</tr>

<tr>
<td>8</td>
<td>spoken subtitles</td>
</tr>

<tr>
<td>9</td>
<td>loudness/DRC</td>
</tr>

<tr>
<td>10-255</td>
<td>

_Reserved for future use_
</td>
</tr>

</table>
</div>

#### SwitchKindTable definition

<div>
<table>

<tr>
<td>

**Table code**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>0</td>
<td>undefined</td>
</tr>

<tr>
<td>1-255</td>
<td>

_Reserved for future use_
</td>
</tr>

</table>
</div>

## AudioSceneConfig::DRCInfo

This XML element of the AudioSceneConfig provides a list of the available DRC effects for the currently processed MPEG-H Audio content:

```xml
<xs:complexType name="DRCInfo">
  <xs:sequence minOccurs="0" maxOccurs="16">
    <xs:element name="drcSetEffectAvailable">
      <xs:complexType>
        <xs:attribute name="index" type="xs:unsignedInt" use="required"/>
      </xs:complexType>
    </xs:element>
  </xs:sequence>
</xs:complexType>
```

XML example:

```xml
<AudioSceneConfig>
  <DRCInfo>
    <drcSetEffectAvailable index="0"/>
    <drcSetEffectAvailable index="1"/>
    <drcSetEffectAvailable index="5"/>
  </DRCInfo>
  ...
</AudioSceneConfig>
```

See ["Dynamic Range Control (DRC)"](#dynamic-range-control-drc) to get detailed information about MPEG-H DRC control.

## AudioSceneConfig::Preset

### Definition

This part of the AudioSceneConfig contains collected information of an MPEG-H preset. If multiple presets are defined in the received MPEG-H Audio bitstream the AudioSceneConfig XML message will contain a list of AudioSceneConfig::Preset elements.

Each preset contains following information:

```xml
<xs:complexType name="Preset">
  <xs:sequence>
    <xs:element name="kind" type="PresetTable" minOccurs="0"/>
    <xs:element name="customKind" type="CustomDescriptor" minOccurs="0"/>
    <xs:choice minOccurs="0" maxOccurs="unbounded">
      <xs:element name="audioElement" type="AudioElement"/>
      <xs:element name="audioElementSwitch" type="AudioElementSwitch"/>
      <xs:element name="nonInteractiveAudioElement" type="NonInteractiveAudioElement"/>
      <xs:element name="nonInteractiveAudioElementSwitch" type="NonInteractiveAudioElementSwitch"/>
    </xs:choice>
  </xs:sequence>
  <xs:attribute name="id" type="xs:int" use="required"/>
  <xs:attribute name="isActive" type="xs:boolean" use="required"/>
  <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
  <xs:attribute name="isDefault" type="xs:boolean" use="required"/>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>id</td>
<td>Preset ID [shall be used in the associated UI event]</td>
</tr>

<tr>
<td>isActive</td>
<td>

Defines whether this preset is currently applied

NOTE: the MPEG-H UI renderer **shall** mark the active preset as selected
</td>
</tr>

<tr>
<td>isAvailable</td>
<td>

Defines whether this preset is currently available for selection

NOTE: the MPEG-H UI renderer **shall** mark an unavailable preset as unselectable
</td>
</tr>

<tr>
<td>isDefault</td>
<td>Defines whether this preset is the default one</td>
</tr>

<tr>
<td>kind</td>
<td>Kind of preset</td>
</tr>

<tr>
<td>customKind</td>
<td>Kind of preset defined as custom text representation</td>
</tr>

<tr>
<td>audioElement</td>
<td>Single audio element</td>
</tr>

<tr>
<td>audioElementSwitch</td>
<td>Group of audio elements</td>
</tr>

<tr>
<td>nonInteractiveAudioElement</td>
<td>Non-interactive single audio element</td>
</tr>

<tr>
<td>nonInteractiveAudioElementSwitch</td>
<td>Non-interactive group of audio elements</td>
</tr>

</table>
</div>

### Example

XML example:

```xml
...
<preset id="1" isActive="true" isAvailable="true" isDefault="false">
  <customKind>
    <description langCode="eng">Broadcast</description>
  </customKind>
</preset>
<preset id="2" isActive="false" isAvailable="true" isDefault="true">
  <customKind>
    <description langCode="eng">Live</description>
  </customKind>
</preset>
<preset id="3" isActive="false" isAvailable="true" isDefault="false">
  <customKind>
    <description langCode="eng">Teamradio</description>
  </customKind>
</preset>
...
```

The XML example above describes an audio scene where 3 presets are defined by the bitstream metadata:

* preset 1 is labeled as "Broadcast" and is currently active
* preset 2 is labeled as "Live" and is defined to be the default preset
* preset 3 is labeled as "Teamradio"

MPEG-H UI renderer example:

<img src="img_ui_xml_ui_preset.png" width="50%">

### ActionEvent

The associated ActionEvent XML message parameter:

<div>
<table>

<tr>
<td>

**ActionEvent parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 30 [IIS_UIM_CMD_PRESET_SELECTED]</td>
</tr>

<tr>
<td>paramInt</td>
<td>ID of the selected preset</td>
</tr>

</table>
</div>

> NOTE: The selection of a preset triggers the generation of a new AudioSceneConfig XML message after the MPEG-H UI manager performs the preset selection

ActionEvent XML message example to select the "Teamradio" preset from the above example:

```xml
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="30" paramInt="3" />
```

## Properties of AudioSceneConfig::audioElement and AudioSceneConfig::audioElementSwitch

An audio element and an audio element switch group can contain the following properties:

* Prominence level property
* Muting property
* Azimuth property
* Elevation property

Each property contains property-related parameters and the following common parameter:

```xml
<xs:complexType name="PropertyCommon">
  <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**PropertyCommon parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>isActionAllowed</td>
<td>If false, the User is not allowed to perform interactivity on this property type</td>
</tr>

</table>
</div>

### AudioSceneConfig::ProminenceLevelProperty

#### Definition

The prominence level property describes all parameters related to the gain control of an audio element or an audio element switch group in relation to the complete audio scene. If the prominence level is changed, the MPEG-H decoder internally adjusts the gains of all other audio elements, so that the overall loudness of the audio scene stays constant.

![ui_xml_prominence_handling.png](img_ui_xml_prominence_handling.png)

The maximal allowed range prominence level is between -63 dB and 31 dB. A broadcaster can limit the allowed range by definition of min/max values for each audio element or audio element switch group.

The current prominence level is a gain that is applied to an an audio element or an audio element switch group. 

NOTE: The prominence level of -63 dB for an audio element or audio element switch group will be mapped to -infinity dB in the MPEG-H decoder as defined in [ISO/IEC 23008-3:2022][isoiec23008-3]

Prominence level property definition:

```xml
<xs:complexType name="PropertyCommon">
  <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
</xs:complexType>
<xs:complexType name="ProminenceLevelProperty">
  <xs:complexContent>
    <xs:extension base="PropertyCommon">
      <xs:attribute name="min" type="xs:decimal" use="required"/>
      <xs:attribute name="max" type="xs:decimal" use="required"/>
      <xs:attribute name="val" type="xs:decimal" use="required"/>
      <xs:attribute name="def" type="xs:decimal" use="required"/>
    </xs:extension>
  </xs:complexContent>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>isActionAllowed</td>
<td>If false, the User is not allowed to perform interactivity on this property type</td>
</tr>

<tr>
<td>min</td>
<td>minimal allowed prominence level in dB</td>
</tr>

<tr>
<td>max</td>
<td>maximal allowed prominence level in dB</td>
</tr>

<tr>
<td>val</td>
<td>current prominence level in dB</td>
</tr>

<tr>
<td>def</td>
<td>default prominence level in dB</td>
</tr>

</table>
</div>

> RECOMMENDATION: If the isActionAllowed parameter is set to "false" the MPEG-H renderer **shall** mark a used UI element for the prominence level as inactive or **shall not** render this UI element for the related audio element or audio element switch group.

#### Example

XML example:

```xml
...
<prominenceLevelProp isActionAllowed="true" min="-20.0" max="12.0" val="0.0" def="0.0" />
...
```

The XML example above defines the prominence property of an audio element or an audio element switch group with following conditions:

* the User is allowed to change the currently set prominence value
* the allowed range is from -20 dB to 12 dB
* the currently set value is 0 dB
* the defined default value is 0 dB

MPEG-H UI renderer example:

<img src="img_ui_xml_ui_prominence.png" width="40%">

#### ActionEvent

The associated ActionEvent XML message parameter:

<div>
<table>

<tr>
<td>

**ActionEvent parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>

= 41 [IIS_UIM_CMD_AUDIO_ELEMENT_PROMINENCE_LEVEL_CHANGED]

or

= 62 [IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_PROMINENCE_LEVEL_CHANGED]
</td>
</tr>

<tr>
<td>paramInt</td>
<td>ID of the corresponding audio element or audio element switch group
</td>
</tr>

<tr>
<td>paramFloat</td>
<td>prominence level to set in dB</td>
</tr>

</table>
</div>

> IMPORTANT: **Constraint for prominence level step size.**
> * While this attribute is defined as a `paramFloat`, the value **shall be an integer number**.
> * The MPEG-H standard defines the minimal step size for prominence as 1 dB. Fractional values (e.g., 3.5) are not supported by the standard's bitstream specification. To ensure consistent behavior, do not include a fraction part; always provide a whole number.

ActionEvent example to set the prominence level for the audio element with id 1 to -6.0 dB:

```xml
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="41" paramInt="1" paramFloat="-6.0" />
```

### AudioSceneConfig::MutingProperty

#### Defintion

The muting property describes parameters related to muting control of an audio element or an audio element switch group

Muting property definition:

```xml
<xs:complexType name="PropertyCommon">
  <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
</xs:complexType>
<xs:complexType name="MutingProperty">
  <xs:complexContent>
    <xs:extension base="PropertyCommon">
      <xs:attribute name="val" type="xs:boolean" use="required"/>
      <xs:attribute name="def" type="xs:boolean" use="required"/>
    </xs:extension>
  </xs:complexContent>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>isActionAllowed</td>
<td>If false, the User is not allowed to perform interactivity on this property type</td>
</tr>

<tr>
<td>val</td>
<td>

current muting state

if true then an audio element or an audio element switch group is muted
</td>
</tr>

<tr>
<td>def</td>
<td>default muting state</td>
</tr>

</table>
</div>

#### Example

XML example:

```xml
...
<mutingProp isActionAllowed="true" val="true" def="false" />
...
```

The XML example above defines the muting property of an audio element or an audio element switch group with following conditions:

* the User is allowed to mute and unmute the associated audio element or an audio element switch group
* the current state is muted
* the defined default state is unmuted

#### ActionEvent

The associated ActionEvent XML message parameter:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>

= 40 [IIS_UIM_CMD _AUDIO_ELEMENT_MUTING_CHANGED]

or

= 61 [IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_MUTING_CHANGED]
</td>
</tr>

<tr>
<td>paramInt</td>
<td>ID of the corresponding audio element or audio element switch group</td>
</tr>

<tr>
<td>paramBool</td>
<td>

= true to mute

= false to unmute
</td>
</tr>

</table>
</div>

ActionEvent example to mute the audio element with id 1:

```xml
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="40" paramInt="1" paramBool="true" />
```

### AudioSceneConfig::AzimuthProperty

#### Defintion

![ui_xml_azimuth.png](img_ui_xml_azimuth.png)

The AzimuthProperty allows the azimuth positioning of an audio element or an audio element switch group within the maximal allowed azimuth range between -180° and 180° as defined in [ISO/IEC 23008-3:2022][isoiec23008-3]. A broadcaster can limit the allowed azimuth range by definition of min/max values for each audio element or audio element switch group. 

The AzimuthProperty does not define the absolute azimuth value of an audio element or an audio element switch group, but is an azimuth offset relative to the position encoded in the bitstream.

Azimuth property definition:

```xml
<xs:complexType name="PropertyCommon">
  <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
</xs:complexType>
<xs:complexType name="AzimuthProperty">
  <xs:complexContent>
    <xs:extension base="PropertyCommon">
      <xs:attribute name="min" type="xs:decimal" use="required"/>
      <xs:attribute name="max" type="xs:decimal" use="required"/>
      <xs:attribute name="val" type="xs:decimal" use="required"/>
      <xs:attribute name="def" type="xs:decimal" use="required"/>
    </xs:extension>
  </xs:complexContent>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>isActionAllowed</td>
<td>If false, the User is not allowed to perform interactivity on this property type</td>
</tr>

<tr>
<td>min</td>
<td>rightmost position in degree</td>
</tr>

<tr>
<td>max</td>
<td>leftmost position in degree</td>
</tr>

<tr>
<td>val</td>
<td>current position in degree</td>
</tr>

<tr>
<td>def</td>
<td>default position in degree</td>
</tr>

</table>
</div>

##### Example

XML example:

```xml
...
<azimuthProp isActionAllowed="true" min="-160.0" max="160.0" val="0.0" def="0.0" />
...
```

The XML example above defines the azimuth property of an audio element or an audio element switch group with following conditions:

* the User is allowed to change the azimuth position of the associated audio element or audio element switch group
* the allowed range is between -160° and 160°
* the current position is set to 0°
* the defined default position is 0°

MPEG-H UI renderer example:

<img src="img_ui_xml_ui_azimuth.png" width="30%">

##### ActionEvent

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType
</td>
<td>

= 42 [IIS_UIM_CMD_AUDIO_ELEMENT_AZIMUTH_CHANGED]

or

= 63 [IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_AZIMUTH_CHANGED]
</td>
</tr>

<tr>
<td>paramInt</td>
<td>ID of the corresponding audio element or audio element switch group</td>
</tr>

<tr>
<td>paramFloat</td>
<td>azimuth degree to set</td>
</tr>

</table>
</div>

> IMPORTANT: **Constraint for azimuth step size (1.5°)**
> * While this attribute is defined as `paramFloat`, values **shall follow a 1.5° step size** as defined by the MPEG-H standard.
> * **Valid values**: Multiples of 1.5 (e.g., `0`, `1.5`, `3.0`, `4.5`, `-1.5`, etc.).
> * **Note:** Avoid using arbitrary fractions (like `1.2` or `1.75`). Always provide values that are divisible by 1.5. Using values that are not multiples of 1.5 (e.g., `1.2` or `1.75`) may result in the decoder rounding to the nearest valid step.

ActionEvent example to set the azimuth position of the audio element with id 1 to 160° degree:

```xml
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="42" paramInt="1" paramFloat="160.0" />
```

### AudioSceneConfig::ElevationProperty

#### Definition

![ui_xml_elevation.png](img_ui_xml_elevation.png)

The ElevationProperty allows the elevation positioning of an audio element or an audio element switch group within the maximal allowed elevation range between -90° and 90° as defined in [ISO/IEC 23008-3:2022][isoiec23008-3]. A broadcaster can limit the allowed elevation range by definition of min/max values for each audio element or audio element switch group. 

The ElevationProperty does not define the absolute elevation value of an audio element or an audio element switch group, but is an elevation offset relative to the position encoded in the bitstream.

Elevation property definition:

```xml
<xs:complexType name="PropertyCommon">
  <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
</xs:complexType>
<xs:complexType name="ElevationProperty">
  <xs:complexContent>
    <xs:extension base="PropertyCommon">
      <xs:attribute name="min" type="xs:decimal" use="required"/>
      <xs:attribute name="max" type="xs:decimal" use="required"/>
      <xs:attribute name="val" type="xs:decimal" use="required"/>
      <xs:attribute name="def" type="xs:decimal" use="required"/>
    </xs:extension>
  </xs:complexContent>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>isActionAllowed</td>
<td>If false, the User is not allowed to perform interactivity on this property type</td>
</tr>

<tr>
<td>min</td>
<td>lowermost position in degree</td>
</tr>

<tr>
<td>max</td>
<td>uppermost position in degree</td>
</tr>

<tr>
<td>val</td>
<td>current position in degree</td>
</tr>

<tr>
<td>def</td>
<td>default position in degree</td>
</tr>

</table>
</div>

#### Example

XML example:

```xml
...
<elevationProp isActionAllowed="true" min="0.0" max="60.0" val="45.0" def="45.0" />
...
```

The XML example above defines the elevation property of an audio element or an audio element switch group with following conditions:

* the User is allowed to change the elevation position of the associated audio element or an audio element switch group
* the allowed range is between 0° and 60°
* the current position is set to 45°
* the defined default position is 45°

MPEG-H UI renderer example:

<img src="img_ui_xml_ui_elevation.png" width="30%">

#### ActionEvent

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>

= 43 [IIS_UIM_CMD_AUDIO_ELEMENT_ELEVATION_CHANGED]

or

= 64 [IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_ELEVATION_CHANGED]
</td>
</tr>

<tr>
<td>paramInt</td>
<td>ID of the corresponding audio element or audio element switch group</td>
</tr>

<tr>
<td>paramFloat</td>
<td>elevation degree to set</td>
</tr>

</table>
</div>

> IMPORTANT: **Constraint for elevation step size (3°)**
> * While this attribute is defined as `paramFloat`, values **shall follow a 3° step size** as defined by the MPEG-H standard.
> * **Valid values:** Multiples of 3 (e.g., `-30`, `0`, `3`, `15`, `90`, etc.).
> * **Note:** Using values that are not multiples of 3 (e.g., `2.5` or `4.0`) may result in the decoder rounding to the nearest valid step.

ActionEvent example to set the elevation position of the audio element with id 1 to 45° degree:

```xml
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="43" paramInt="1" paramFloat="45.0" />
```

## AudioSceneConfig::audioElement

### Defintion

This part of the audio scene configuration describes all parameters related to an audio element:

* Audio element availability
* Prominence level property
* Muting property
* Azimuth property
* Elevation property

Each audio element contains the following information:

```xml
<xs:complexType name="AudioElement">
  <xs:sequence>
    <xs:element name="prominenceLevelProp" type="ProminenceLevelProperty" minOccurs="0"/>
    <xs:element name="mutingProp" type="MutingProperty" minOccurs="0"/>
    <xs:element name="azimuthProp" type="AzimuthProperty" minOccurs="0"/>
    <xs:element name="elevationProp" type="ElevationProperty" minOccurs="0"/>
    <xs:element name="kind" type="AudioElementKind" minOccurs="0"/>
    <xs:element name="customKind" type="CustomAudioElementKind" minOccurs="0"/>
  </xs:sequence>
  <xs:attribute name="id" type="xs:int" use="required"/>
  <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>id</td>
<td>

audio element ID

will be used in the associated ActionEvent XML messages
</td>
</tr>

<tr>
<td>isAvailable</td>
<td>

defines whether this audio element is currently available.

NOTE: If an audio element is not available the MPEG-H UI renderer shall not display any UI elements for the audio element and its properties or mark the audio element and its properties as currently unavailable.
</td>
</tr>

<tr>
<td>prominenceLevelProp</td>
<td>

Prominence level property (see ["AudioSceneConfig::ProminenceLevelProperty"](#audiosceneconfigprominencelevelproperty))

</td>
</tr>

<tr>
<td>mutingProp</td>
<td>

Muting property (see ["AudioSceneConfig::MutingProperty"](#audiosceneconfigmutingproperty))

</td>
</tr>

<tr>
<td>azimuthProp</td>
<td>

Azimuth property (see ["AudioSceneConfig::AzimuthProperty"](#audiosceneconfigazimuthproperty))

</td>
</tr>

<tr>
<td>elevationProp</td>
<td>

Elevation property (see ["AudioSceneConfig::ElevationProperty"](#audiosceneconfigelevationproperty))

</td>
</tr>

<tr>
<td>kind</td>
<td>Kind of audio element</td>
</tr>

<tr>
<td>customKind</td>
<td>Kind of audio element defined as custom text representation</td>
</tr>

</table>
</div>

### @langCode attribute in AudioSceneConfig::AudioElementKind and AudioSceneConfig::CustomAudioElementKind

The @langCode attribute of an audio element will be used to describe the language of the associated audio content. This information can be used by the MPEG-H UI renderer to visualize the language of the associated audio content: e.g. drawing a country flag

### Example

XML example of an audio element with prominence level and elevation properties:

```xml
...
<audioElement id="123" isAvailable="true">
  <prominenceLevelProp isActionAllowed="true" min="-20.0" max="12.0" val="-6.0" def="0.0" />
  <elevationProp isActionAllowed="true" min="0.0" max="60.0" val="45.0" def="0.0" />
  <customKind langCode="ger">
    <description langCode="ger">Kommentator</description>
    <description langCode="eng">Commentator</description>
    <description langCode="ita">Commentatore</description>
  </customKind>
</audioElement>
...
```

The XML example above defines an audio element with id = 123 and indicates that:

* this audio element is available
* the User can change the prominence level in the range from -20.0 dB to 12.0 dB
* the currently set prominence value is -6.0 dB
* the defined default value for prominence is 0.0 dB
* the User can change the elevation position of this audio element by an elevation offset in the allowed range from 0° to 60°
* the current elevation position is set to 45°
* the defined default elevation position is 0°
* the User is NOT allowed to mute/unmute this audio element
* the User is NOT allowed to change the azimuth position of this audio element
* the audio content of this audio element is in German language
* this audio element is labeled:
  * in German as "Kommentator"
  * in English as "Commentator"
  * in Italian as "Commentatore"

MPEG-H UI renderer example:

<img src="img_ui_xml_ui_audioelement.png" width="50%">

### ActionEvent

See ActionEvent of the corresponding audio element property:

* ActionEvent for prominence property
* ActionEvent for muting property
* ActionEvent for azimuth property
* ActionEvent for elevation property

## AudioSceneConfig::audioElementSwitch

### Definition

This part of AudioSceneConfig XML message describes all parameters related to an audio element switch group:

* audio element switch group availability
* Audio element option list
* Prominence level property
* Muting property
* Azimuth property
* Elevation property

Each audio element switch group contains the following information:

```xml
<xs:complexType name="AudioElementSwitch">
  <xs:sequence>
    <xs:element name="prominenceLevelProp" type="ProminenceLevelProperty" minOccurs="0"/>
    <xs:element name="mutingProp" type="MutingProperty" minOccurs="0"/>
    <xs:element name="azimuthProp" type="AzimuthProperty" minOccurs="0"/>
    <xs:element name="elevationProp" type="ElevationProperty" minOccurs="0"/>
    <xs:element name="audioElements">
      <xs:complexType>
        <xs:sequence>
          <xs:element name="audioElement" type="AudioElementSwitchItem" maxOccurs="unbounded"/>
        </xs:sequence>
      </xs:complexType>
    </xs:element>
    <xs:element name="kind" type="SwitchKindTable" minOccurs="0"/>
    <xs:element name="customKind" type="CustomDescriptor" minOccurs="0"/>
  </xs:sequence>
  <xs:attribute name="id" type="xs:int" use="required"/>
  <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
  <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>id</td>
<td>

audio element switch group ID

will be used in the associated ActionEvent XML messages
</td>
</tr>

<tr>
<td>isAvailable</td>
<td>

Defines whether this audio element switch group is currently available.

NOTE: If an audio element switch group is not available the MPEG-H UI renderer **shall not** display any UI elements for the audio element switch group and its properties or mark the audio element switch group and its properties as currently unavailable.
</td>
</tr>

<tr>
<td>isActionAllowed</td>
<td>If false, the User is not allowed to select an audio element item from the audio element option list</td>
</tr>

<tr>
<td>prominenceLevelProp</td>
<td>

Prominence level property (see ["AudioSceneConfig::ProminenceLevelProperty"](#audiosceneconfigprominencelevelproperty))

</td>
</tr>

<tr>
<td>mutingProp</td>
<td>

Muting property (see ["AudioSceneConfig::MutingProperty"](#audiosceneconfigmutingproperty))

</td>
</tr>

<tr>
<td>azimuthProp</td>
<td>

Azimuth property (see ["AudioSceneConfig::AzimuthProperty"](#audiosceneconfigazimuthproperty))

</td>
</tr>

<tr>
<td>elevationProp</td>
<td>

Elevation property (see ["AudioSceneConfig::ElevationProperty"](audiosceneconfigelevationproperty))

</td>
</tr>

<tr>
<td>kind</td>
<td>Kind of audio element switch group</td>
</tr>

<tr>
<td>customKind</td>
<td>Kind of audio element switch group defined as custom text representation</td>
</tr>

<tr>
<td>audioElement</td>
<td>List of audio elements options</td>
</tr>

</table>
</div>

### audio element switch group option

Each audio element option in the audio element switch group contains the following information:

```xml
<xs:complexType name="AudioElementSwitchItem">
  <xs:sequence>
    <xs:element name="kind" type="AudioElementKind" minOccurs="0"/>
    <xs:element name="customKind" type="CustomAudioElementKind" minOccurs="0"/>
  </xs:sequence>
  <xs:attribute name="id" type="xs:int" use="required"/>
  <xs:attribute name="isActive" type="xs:boolean" use="required"/>
  <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
  <xs:attribute name="isSelectable" type="xs:boolean" default="true"/>
  <xs:attribute name="isDefault" type="xs:boolean" use="required"/>
</xs:complexType>
```

<div>
<table>

<tr>
<td>

**XSD element/attribute**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>id</td>
<td>Option ID will be used in the associated ActionEvent XML</td>
</tr>

<tr>
<td>isAvailable</td>
<td>

Defines whether this audio element switch group item is currently available.

NOTE: If an audio element switch group item is not available, the UI element associated with this audio element switch group item **shall** be marked as unavailable.
</td>
</tr>

<tr>
<td>isSelectable
</td>
<td>

This attribute will be used to signalize that an audio element switch group item, if it is delivered in a secondary stream (hybrid delivery), can or cannot be retrieved. For the audio element switch group items in the main stream this attribute is always set to "true".

NOTE: If an audio element switch group item is not selectable, the MPEG-H UI renderer **shall** **not** allow to select such an element or **shall** **not** render the UI element for such an element.
</td>
</tr>

<tr>
<td>isActive</td>
<td>Defines whether this audio element option is currently selected</td>
</tr>

<tr>
<td>isDefault</td>
<td>Defines whether this audio element option is default</td>
</tr>

<tr>
<td>kind</td>
<td>Kind of audio element option</td>
</tr>

<tr>
<td>customKind</td>
<td>Kind of audio element option defined as custom text representation</td>
</tr>

</table>
</div>

### @langCode attribute in AudioSceneConfig::AudioElementKind and AudioSceneConfig::CustomAudioElementKind

The @langCode attribute of an audio element switch group or audio element switch group option will be used to describe the language of the associated audio content. This information can be used by the MPEG-H UI renderer to visualize the language of the associated audio content: e.g. drawing a country flag

### Example

XML example of an audio element switch group:

```xml
...
<audioElementSwitch id="123" isAvailable="true" isActionAllowed="true">
  <prominenceLevelProp isActionAllowed="true" min="-20.0" max="12.0" val="-6.0" def="0.0" />
  <mutingProp isActionAllowed="false" val="false" def="false" />
  <elevationProp isActionAllowed="true" min="0.0" max="60.0" val="45.0" def="0.0" />
  <audioElements>
    <audioElement id="20" isAvailable="true" isActive="true" isDefault="true" isSelectable="true">
      <customKind langCode="ger">
        <description langCode="ger">Deutsch</description>
        <description langCode="eng">German</description>
      </customKind>
    </audioElement>
    <audioElement id="21" isAvailable="true" isActive="false" isDefault="false" isSelectable="true">
      <customKind langCode="spa">
        <description langCode="ger">Spanisch</description>
        <description langCode="eng">Spanish</description>
      </customKind>
    </audioElement>
    <customKind>
      <description langCode="ger">Kommentator</description>
      <description langCode="eng">Commentator</description>
    </customKind>
  </audioElements>
</audioElementSwitch>
...
```

The XML example above defines an audio element switch group with id = 123 and indicates that:

* this audio element switch group is available
* the User can change the prominence level in the range from -20.0 dB to 12.0 dB
* the currently set prominence value is -6.0 dB
* the defined default value for prominence is 0.0 dB
* the User can change the elevation position of this audio element switch group in the allowed range from 0° to 60°
* the current elevation <span dir="">position</span> is set to 45°
* the defined default elevation position is 0°
* the User is NOT allowed to mute/unmute this audio element (explicitly indicated in the AudioSceneConfig XML message)
* the User is NOT allowed to change the azimuth position of this audio element
* this audio element switch group is labeled:
  * in German as "Kommentator"
  * in English as "Commentator"
* this audio element switch group contains the following audio element items:
  * audio element with id = 20 with the following information:
    * this audio element item is available
    * this audio element item is currently active (selected)
    * this audio element item is defined as the default option
    * this audio element item can be selected
    * the audio content of this audio element item is in German language
    * this audio element item is labeled:
      * in German as "Deutsch"
      * in English as "German"
  * audio element with id = 21 with the following information:
    * this audio element item is available
    * this audio element item is currently NOT active
    * this audio element item can be selected
    * the audio content of this audio element item is in Spanish language
    * this audio element item is labeled:
      * in German as "Spanisch"
      * in English as "Spanish"

MPEG-H UI renderer example:

<img src="img_ui_xml_ui_audiogroup.png" width="50%">

### ActionEvent

The action events of the audio element switch group properties (prominence level / muting / elevation / azimuth) are described in the corresponding property section.

The ActionEvent XML message for the audio element option selection contains:

<div>
<table>

<tr>
<td>

**ActionEvent parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 60 [IIS_UIM_CMD_AUDIO_ELEMENT_SWITCH_SELECTED]</td>
</tr>

<tr>
<td>paramInt</td>
<td>ID of the corresponding audio element switch group</td>
</tr>

<tr>
<td>paramFloat</td>
<td>ID of the selected audio element option</td>
</tr>

</table>
</div>

ActionEvent example selection of Spanish language in the above configuration example:

```xml
<ActionEvent uuid="12345678-1234-1234-1234-123456789012" version="11.0" actionType="60" paramInt="123" paramFloat="21" />
```

# AudioSceneConfig::nonInteractiveAudioElementSwitch and AudioSceneConfig::nonInteractiveAudioElementSwitch

## Definition

This part of the audio scene configuration describes non-interactive audio elements and non-interactive audio element switches.


# Reset

The IIS_UIM_CMD_RESET command allows to reset the audio scene configuration of the current MPEG-H bitstream to the default state (selection of default preset).

The ActionEvent XML message for reset command contains:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>Corresponding UUID of the AudioSceneConfig XML message</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 0 [IIS_UIM_CMD_RESET]</td>
</tr>

</table>
</div>

# Preferred audio language

The MPEG-H UI manager provides a unique feature to automatically select a language from the available audio element dialogue options in the bitstream based on the user-preferred language selection.

The ActionEvent XML message for the preferred audio language selection contains:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 70 [IIS_UIM_CMD_AUDIO_LANGUAGE_SELECTED]</td>
</tr>

<tr>
<td>paramText</td>
<td>ISO639-2 3-letter-code</td>
</tr>

<tr>
<td>paramInt</td>
<td>

Priority:

* allowed value range from 0 to 9.
* 0 means highest priority

NOTE: The priorities have to be set in ascending order without gaps
</td>
</tr>

</table>
</div>

The MPEG-H UI manager interface allows for setting a list of preferred languages. The @paramInt attribute can be used to define the priority of the corresponding preferred language.

> NOTE: A new "set preferred language" action event would rewrite an already set preferred language with the same priority value.

The following diagram shows the preferred language selection behavior:

<img src="img_ui_xml_preferred_language_handling.png" width="70%">

It is recommended to provide the selection of the preferred language as a system setting:

<img src="img_ui_xml_ui_preferred_language.png" width="30%">

# Preferred label language

Similar to the preferred audio language, the MPEG-H UI manager provides a unique feature to automatically select a preferred language of the labels to be inserted to AudioSceneConfig XML message. The system framework or MPEG-H UI renderer component can request to select a particular label language from all available multi-lingual representations of a label in the bitstream.

> NOTE: The availability of the selected preferred label language depends on the metadata of the processed MPEG-H Audio bitstream.

The ActionEvent content:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 71 [IIS_UIM_CMD_INTERFACE_LANGUAGE_SELECTED]</td>
</tr>

<tr>
<td>paramText</td>
<td>ISO639-2 3-letter-code</td>
</tr>

<tr>
<td>paramInt</td>
<td>

Priority:

allowed value range from 0 to 9.

0 means highest priority

NOTE: The priorities have to be set in ascending order without gaps.
</td>
</tr>

</table>
</div>

The MPEG-H UI manager interface allows for setting a list of preferred label languages. The @paramInt attribute can be used to define the priority of the corresponding preferred label language.

> NOTE: A new "set preferred label language" action event would rewrite an already set preferred label language with the same priority value.

It is recommended to provide the selection of the preferred label language as a system setting. The selection of the preferred label language can be combined with the preferred audio language selection.

# Device category selection

Dependent on the category of the playback device and the expected available dynamic range of a typical listening situation, a target loudness value is set at the MPEG-H decoder.

For different playback device categories the following target loudness values are typical:

<div>
<table>

<tr>
<td>

**Device category**
</td>
<td>

**Available dynamic range**
</td>
<td>

**Target Loudness (LKFS)**
</td>
</tr>

<tr>
<td>AVR with high quality loudspeakers</td>
<td>high dynamic range</td>
<td>-31</td>
</tr>

<tr>
<td>TV with integrated speakers</td>
<td>medium dynamic range</td>
<td>-24</td>
</tr>

<tr>
<td>mobile device</td>
<td>restricted dynamic range</td>
<td>-16</td>
</tr>

</table>
</div>

If the playback device category is not fixed or unknown at the decoder, the MPEG-H UI Manager allows to override the playback device category using a system setting.

Example of device category selection menu:

<img src="img_ui_xml_ui_target_device.png" width="30%">

To set the desired target loudness the ActionEvent XML message shall contain following information:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 20 [IIS_UIM_CMD_TARGET_LOUDNESS]</td>
</tr>
<tr>
<td>paramFloat</td>
<td>

Target loudness in LKFS according to ITU-R BS.1770-4.

or special value -128
</td>
</tr>

</table>
</div>

ActionEvent XML message example for target loudness configuration for TV device category:

```xml
<ActionEvent uuid="00000000-0000-0000-0000-000000000000" version="11.0" actionType="20" paramFloat="-24.0" />
```

Target loudness values are restricted to the range between -63 and -10 LKFS.

The special target loudness value of -128 is used for falling back to the target loudness that has been set at the decoder. This special value is the default value of the MPEG-H UI manager.

# Selection of accessibility mode

The accessibility feature of the MPEG-H UI manager allows for automatic selection of an accessibility mode if this is available in a bitstream.

The accessibility mode feature like a preferred audio language feature is a system preference and will be automatically applied after each config change or after a new accessibility mode is selected.

Supported accessibility modes:

<div>
<table>

<tr>
<td>

**ID**
</td>
<td>

**MODE**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>0</td>
<td>NONE</td>
<td>No accessibility mode will be applied.</td>
</tr>

<tr>
<td>1</td>
<td>VISUAL_IMPAIRED</td>
<td>Visual impaired accessibility mode</td>
</tr>

<tr>
<td>2</td>
<td>LIGHT_HEARING_IMPAIRED</td>
<td>Light hearing impaired accessibility mode</td>
</tr>

<tr>
<td>3</td>
<td>HEAVY_HEARING_IMPAIRED</td>
<td>Heavy hearing impaired accessibility mode</td>
</tr>

<tr>
<td>4</td>
<td>VISUAL_HEARING_IMPAIRED</td>
<td>Visual and hearing impaired accessibility mode</td>
</tr>

</table>
</div>

Example of accessibility mode selection menu:

<img src="img_ui_xml_ui_accessibility_mode.png" width="30%">

The ActionEvent XML message contains:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 31 [IIS_UIM_CMD_ACCESSIBILITY_PREFERENCE]</td>
</tr>

<tr>
<td>paramInt</td>
<td>Accessibility mode ID (see table above)</td>
</tr>

</table>
</div>

# Dynamic Range Control (DRC)

## Selection of DRC effect

The MPEG-H UI manager interface allows to request to apply one of the defined DRC effect types.\
Currently following DRC effects are allowed:

<div>
<table>

<tr>
<td>

**DRC effect ID**
</td>
<td>

**DRC effect**
</td>
<td>

**Short name**
</td>
</tr>

<tr>
<td>-1</td>
<td>Off</td>
<td>OFF</td>
</tr>

<tr>
<td>0</td>
<td>None</td>
<td>NONE</td>
</tr>

<tr>
<td>1</td>
<td>Late night</td>
<td>NIGHT</td>
</tr>

<tr>
<td>2</td>
<td>Noisy environment</td>
<td>NOISY</td>
</tr>

<tr>
<td>3</td>
<td>Limited playback range</td>
<td>LIMITED</td>
</tr>

<tr>
<td>4</td>
<td>Low playback level</td>
<td>LOWLEVEL</td>
</tr>

<tr>
<td>5</td>
<td>Dialog enhancement</td>
<td>DIALOG</td>
</tr>

<tr>
<td>6</td>
<td>General compression</td>
<td>GENERAL</td>
</tr>

</table>
</div>

NOTES:

* The usage of a DRC effect ID not defined in this table can cause unexpected DRC behavior
* DRC effect "Off" disables DRC processing
* DRC effect "None" also disables DRC processing, but automatically enables DRC processing if necessary to prevent signal clipping
* DRC effect "General compression" can be used for enabling DRC without particular DRC effect type request.

The special DRC effect ID value of -2 is used for falling back to the DRC effect that has been set at the decoder. This special value is the default value of the UI manager.

The system framework shall provide the possibility to select the desired DRC effect type as a system-wide setting. Additionally to the user selection of a desired DRC effect type, the system framework can also provide a way for an automatic switch to a specific DRC effect type: e.g. selection of "NIGHT" DRC effect type for a specific time of the day.

To set the DRC effect the ActionEvent shall contain following information:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 10 [IIS_UIM_CMD_DRC_SELECTED]</td>
</tr>

<tr>
<td>paramInt</td>
<td>DRC effect ID (see above table), or special value -2.</td>
</tr>

</table>
</div>

> NOTE: With this ActionEvent the user or the system just requests to apply a desired DRC effect type. The actually applied DRC effect depends on the following condition:
>
> * The MPEG-H bitstream contains DRC metadata for the desired DRC effect type.

In the case, where the MPEG-H bitstream doesn't contain DRC metadata for the desired DRC effect type, the MPEG-H UI manager applies a predefined fallback DRC selection strategy.

To allow a visual feedback about existing DRC effect types in the current MPEG-H bitstream, the AudioSceneConfig XML message can contain information about the availability of specific DRC effect types:

```xml
<xs:complexType name="DRCInfo">
  <xs:sequence minOccurs="0" maxOccurs="16">
    <xs:element name="drcSetEffectAvailable">
      <xs:complexType>
        <xs:attribute name="index" type="xs:unsignedInt" use="required"/>
      </xs:complexType>
    </xs:element>
  </xs:sequence>
</xs:complexType>
```

Following XML example of DRC info shows that only NONE, NIGHT and DIALOG effects are available for the current MPEG-H bitstream:

```xml
<AudioSceneConfig>
  <DRCInfo>
    <drcSetEffectAvailable index=0/>
    <drcSetEffectAvailable index=1/>
    <drcSetEffectAvailable index=5/>
  </DRCInfo>
  ...
</AudioSceneConfig>
```

> NOTE: The availability information of the DRC effects should only be used as additional information to be presented to the user. The non-availability of a DRC effect type shall not prevent its selection. As defined before, the MPEG-H UI manager will follow a predefined fallback strategy in case the selected DRC effect type is not available.

## Scaling of DRC gains

The DRC effect as described above is accomplished by applying a time-varying gain to the audio signal, that is conveyed as metadata in the bitstream.

This time-varying DRC gain can be mitigated by the DRC boost and compress scaling factors. These factors between 0.0 and 1.0 are applied to the DRC gain values in dB. This will lead to increased dynamics of the audio signal.

The boost scaling factor is only applied to positive dB values of the DRC gain. It will affect the dynamics of soft parts of the audio signal. On the other hand, the compress scaling factor is only applied to negative dB values of the DRC gain. It will affect the dynamics of loud parts of the audio signal.

To set the DRC boost and compress scaling factors, the ActionEvent shall contain following information:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>

= 11 [IIS_UIM_CMD_DRC_BOOST]

or

= 12 [IIS_UIM_CMD_DRC_COMPRESS]
</td>
</tr>

<tr>
<td>paramFloat</td>
<td>

Scaling factor on amplifying DRC gains (actionType 11)

or

scaling factor on attenuating DRC gains (actionType 12)
</td>
</tr>

</table>
</div>

The scaling factors are restricted to the range between 0.0 and 1.0.

The default value is 1.0 for both factors.

# Selection of Album Mode

The MPEG-D DRC Album Mode should be activated if the songs of an album are played back in album order.

With activated Album Mode, the Album Loudness value will be selected by the decoder if present in the bitstream.

The Album Mode should not be activated for using a custom playlist or shuffle playback.

With deactivated Album Mode, the Program or Anchor Loudness value will be selected by the decoder. Moreover, MPEG-D DRC Fading gains are applied to the signal if present in the bitstream.

To toggle the Album Mode, the ActionEvent shall contain following information:

<div>
<table>

<tr>
<td>

**ActionEvent** **parameter**
</td>
<td>

**Description**
</td>
</tr>

<tr>
<td>Uuid</td>
<td>= 00000000-0000-0000-0000-000000000000</td>
</tr>

<tr>
<td>Version</td>
<td>= 11.0</td>
</tr>

<tr>
<td>actionType</td>
<td>= 21 [IIS_UIM_CMD_ALBUM_MODE]</td>
</tr>

<tr>
<td>paramBool</td>
<td>

= true to activate Album Mode

= false to deactivate Album Mode
</td>
</tr>

</table>
</div>

The default value is false.

# XML/UI Examples

## Example 1

<details>
<summary>Example 1 AudioSceneConfig XML</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<AudioSceneConfig uuid="00100000-0000-0000-0000-000000000000" version="11.0" configChanged="false">
  <DRCInfo>
    <drcSetEffectAvailable index="0" />
    <drcSetEffectAvailable index="1" />
    <drcSetEffectAvailable index="2" />
    <drcSetEffectAvailable index="5" />
    <drcSetEffectAvailable index="6" />
  </DRCInfo>
  <presets>
    <preset id="0" isActive="true" isDefault="true" isAvailable="true">
      <customKind>
        <description langCode="eng">Default</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <kind table="ContentKindTable" code="4" />
        <customKind langCode="eng">
          <description langCode="eng">Ambience</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElement id="100" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="2" />
        <customKind langCode="eng">
          <description langCode="eng">Dialogue</description>
        </customKind>
      </audioElement>
    </preset>
  </presets>
</AudioSceneConfig>
```
</details>

<details>
<summary>Example 1 description</summary>

* DRC effects 0, 1, 2, 5 and 6 are available
* One available preset with id 0:
  * Has no associated PresetKind
  * Has English label "Default"
  * Is currently active preset
  * Is defined as default preset
  * Contains two audio elements:
    * Audio element with id 0:
      * Audio content is of ContentKind 4 (= "effect")
      * Audio content is in English language
      * Has English label "Ambience"
      * No user interactivity is allowed
    * Audio element with id 100:
      * Audio content is of ContentKind 2 (= "dialogue")
      * Audio content is in English language
      * Has English label "Dialogue"
      * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: 0.0 dB
      * Current prominence level value is set to 0.0 dB
      * Muting is not allowed
      * Positioning is not allowed
</details>

MPEG-H Browser UI basic theme example:

<img src="img_ui_xml_ui_example1.png" width="50%">

## Example 2

<details>
<summary>Example 2 AudioSceneConfig XML</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<AudioSceneConfig uuid="12600000-0000-0000-0000-000000000000" version="11.0" configChanged="false">
  <DRCInfo>
    <drcSetEffectAvailable index="0" />
    <drcSetEffectAvailable index="1" />
    <drcSetEffectAvailable index="2" />
    <drcSetEffectAvailable index="3" />
    <drcSetEffectAvailable index="4" />
    <drcSetEffectAvailable index="5" />
    <drcSetEffectAvailable index="6" />
  </DRCInfo>
  <presets>
    <preset id="0" isActive="true" isDefault="true" isAvailable="true">
      <customKind>
        <description langCode="eng">TV</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Bed</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElement id="30" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="-20.0" val="-20.0" isActionAllowed="true" />
        <customKind langCode="eng">
          <description langCode="eng">PA</description>
        </customKind>
      </audioElement>
      <audioElementSwitch id="10" isAvailable="true" isActionAllowed="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <elevationProp min="0.0" max="45.0" def="0.0" val="0.0" isActionAllowed="true" />
        <audioElements>
          <audioElement id="100" isActive="true" isDefault="true" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="eng">
              <description langCode="eng">Voiceover English</description>
              <description langCode="ger">Voiceover Englisch</description>
            </customKind>
          </audioElement>
          <audioElement id="101" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="chi">
              <description langCode="eng">Voiceover Chinese</description>
              <description langCode="ger">Voiceover Chinesisch</description>
            </customKind>
          </audioElement>
          <audioElement id="102" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="hin">
              <description langCode="eng">Voiceover Hindi</description>
              <description langCode="ger">Voiceover Hindi</description>
            </customKind>
          </audioElement>
          <audioElement id="103" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="spa">
              <description langCode="eng">Voiceover Spanish</description>
              <description langCode="ger">Voiceover Spanisch</description>
            </customKind>
          </audioElement>
          <audioElement id="104" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="por">
              <description langCode="eng">Voiceover Portuguese</description>
              <description langCode="ger">Voiceover Portugiesisch</description>
            </customKind>
          </audioElement>
          <audioElement id="105" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="ger">
              <description langCode="eng">Voiceover German</description>
              <description langCode="ger">Voiceover Deutsch</description>
            </customKind>
          </audioElement>
          <audioElement id="106" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="ara">
              <description langCode="eng">Voiceover Arabic</description>
              <description langCode="ger">Voiceover Arabisch</description>
            </customKind>
          </audioElement>
        </audioElements>
        <customKind>
          <description langCode="eng">Voiceover</description>
        </customKind>
      </audioElementSwitch>
    </preset>
    <preset id="1" isActive="false" isDefault="false" isAvailable="true">
      <kind table="PresetTable" code="5" />
      <customKind>
        <description langCode="eng">Dialog Boost</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Bed</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElement id="30" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="-20.0" val="-20.0" isActionAllowed="true" />
        <customKind langCode="eng">
          <description langCode="eng">PA</description>
        </customKind>
      </audioElement>
      <audioElementSwitch id="10" isAvailable="true" isActionAllowed="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="6.0" val="6.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <elevationProp min="0.0" max="45.0" def="0.0" val="0.0" isActionAllowed="true" />
        <audioElements>
          <audioElement id="100" isActive="true" isDefault="true" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="eng">
              <description langCode="eng">Voiceover English</description>
              <description langCode="ger">Voiceover Englisch</description>
            </customKind>
          </audioElement>
          <audioElement id="101" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="chi">
              <description langCode="eng">Voiceover Chinese</description>
              <description langCode="ger">Voiceover Chinesisch</description>
            </customKind>
          </audioElement>
          <audioElement id="102" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="hin">
              <description langCode="eng">Voiceover Hindi</description>
              <description langCode="ger">Voiceover Hindi</description>
            </customKind>
          </audioElement>
          <audioElement id="103" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="spa">
              <description langCode="eng">Voiceover Spanish</description>
              <description langCode="ger">Voiceover Spanisch</description>
            </customKind>
          </audioElement>
          <audioElement id="104" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="por">
              <description langCode="eng">Voiceover Portuguese</description>
              <description langCode="ger">Voiceover Portugiesisch</description>
            </customKind>
          </audioElement>
          <audioElement id="105" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="ger">
              <description langCode="eng">Voiceover German</description>
              <description langCode="ger">Voiceover Deutsch</description>
            </customKind>
          </audioElement>
          <audioElement id="106" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="7" />
            <customKind langCode="ara">
              <description langCode="eng">Voiceover Arabic</description>
              <description langCode="ger">Voiceover Arabisch</description>
            </customKind>
          </audioElement>
        </audioElements>
        <customKind>
          <description langCode="eng">Voiceover</description>
        </customKind>
      </audioElementSwitch>
    </preset>
    <preset id="2" isActive="false" isDefault="false" isAvailable="true">
      <kind table="PresetTable" code="7" />
      <customKind>
        <description langCode="eng">Audio Description</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Bed</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElement id="30" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="-20.0" val="-20.0" isActionAllowed="true" />
        <customKind langCode="eng">
          <description langCode="eng">PA</description>
        </customKind>
      </audioElement>
      <audioElement id="31" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-120.0" max="120.0" def="45.0" val="45.0" isActionAllowed="true" />
        <elevationProp min="0.0" max="45.0" def="10.0" val="10.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="9" />
        <customKind langCode="eng">
          <description langCode="eng">Audio Description</description>
        </customKind>
      </audioElement>
      <audioElement id="100" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <elevationProp min="0.0" max="45.0" def="0.0" val="0.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="7" />
        <customKind langCode="eng">
          <description langCode="eng">Voiceover English</description>
          <description langCode="ger">Voiceover Englisch</description>
        </customKind>
      </audioElement>
    </preset>
    <preset id="3" isActive="false" isDefault="false" isAvailable="true">
      <customKind>
        <description langCode="eng">Live</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Bed</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElement id="30" isAvailable="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <customKind langCode="eng">
          <description langCode="eng">PA</description>
        </customKind>
      </audioElement>
    </preset>
  </presets>
</AudioSceneConfig>
```
</details>
<details>
<summary>Example 2 description</summary>

* All DRC effects are available
* Four available presets:
  * Preset with id 0:
    * Has no associated PresetKind
    * Has English label "TV"
    * Is currently active preset
    * Is defined as default preset
    * Contains two audio elements and one audio element switch group:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Bed"
        * No user interactivity is allowed
      * Audio element with id 30:
        * Has no associated ContentKind
        * Has English label "PA"
        * Audio content is in English language
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: -20.0 dB
        * Current prominence level value is set to -20.0 dB
        * Muting is not allowed
        * Positioning is not allowed
      * Audio element switch group with id 10:
        * Group label in English is "Voiceover"
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Allowed elevation offset in range from 0° to 45°, default: 0°
        * Current elevation offset value is set to 0°
        * Available options:
          * Audio element with id 100:
            * Audio content is of ContentKind 7 (= "voiceover")
            * is currently active option
            * is default option
            * can be selected
            * Has English label "Voiceover English"
            * Has German label "Voiceover Englisch"
            * Audio content is in English language
          * Audio element with id 101:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Chinese"
            * Has German label "Voiceover Chinesisch"
            * Audio content is in Chinese language
          * Audio element with id 102:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Hindi"
            * Has German label "Voiceover Hindi"
            * Audio content is in Hindi language
          * Audio element with id 103:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Spanish"
            * Has German label "Voiceover Spanisch"
            * Audio content is in Spanish language
          * Audio element with id 104:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Portuguese"
            * Has German label "Voiceover Portugiesisch"
            * Audio content is in Portuguese language
          * Audio element with id 105:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover German"
            * Has German label "Voiceover Deutsch"
            * Audio content is in German language
          * Audio element with id 106:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Arabic"
            * Has German label "Voiceover Arabisch"
            * Audio content is in Arabic language
  * Preset with id 1:
    * Is of PresetKind 5 (= "hearing impaired (light)")
    * Has English label "Dialog Boost"
    * Contains two audio elements and one audio element switch group:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Bed"
        * No user interactivity is allowed
      * Audio element with id 30:
        * Has no associated ContentKind
        * Has English label "PA"
        * Audio content is in English language
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: -20.0 dB
        * Current prominence level value is set to -20.0 dB
        * Muting is not allowed
        * Positioning is not allowed
      * Audio element switch group with id 10:
        * Group label in English is "Voiceover"
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: 6.0 dB
        * Current prominence level value is set to 6.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Allowed elevation offset in range from 0° to 45°, default: 0°
        * Current elevation offset value is set to 0°
        * Available options:
          * Audio element with id 100:
            * Audio content is of ContentKind 7 (= "voiceover")
            * is currently active option
            * is default option
            * can be selected
            * Has English label "Voiceover English"
            * Has German label "Voiceover Englisch"
            * Audio content is in English language
          * Audio element with id 101:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Chinese"
            * Has German label "Voiceover Chinesisch"
            * Audio content is in Chinese language
          * Audio element with id 102:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Hindi"
            * Has German label "Voiceover Hindi"
            * Audio content is in Hindi language
          * Audio element with id 103:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Spanish"
            * Has German label "Voiceover Spanisch"
            * Audio content is in Spanish language
          * Audio element with id 104:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Portuguese"
            * Has German label "Voiceover Portugiesisch"
            * Audio content is in Portuguese language
          * Audio element with id 105:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover German"
            * Has German label "Voiceover Deutsch"
            * Audio content is in German language
          * Audio element with id 106:
            * Audio content is of ContentKind 7 (= "voiceover")
            * can be selected
            * Has English label "Voiceover Arabic"
            * Has German label "Voiceover Arabisch"
            * Audio content is in Arabic language
  * Preset with id 2:
    * Is of PresetKind 7 (= "visually impaired / audio description")
    * Has English label "Audio Description"
    * Contains four audio elements:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Bed"
        * No user interactivity is allowed
      * Audio element with id 30:
        * Has no associated ContentKind
        * Has English label "PA"
        * Audio content is in English language
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: -20.0 dB
        * Current prominence level value is set to -20.0 dB
        * Muting is not allowed
      * Audio element with id 31:
        * Audio content is of ContentKind 9 (= "audiodescription/visually impaired")
        * Has English label "Audio Description"
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -120° to 120°, default: 45°
        * Current azimuth offset value is set to 45°
        * Allowed elevation offset in range from 0° to 45°, default: 0°
        * Current elevation offset value is set to 0°
      * Audio element with id 100:
        * Audio content is of ContentKind 7 (= "voiceover")
        * Has English label "Voiceover English"
        * Has German label "Voiceover Englisch"
        * Audio content is in English language
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: -20.0 dB
        * Current prominence level value is set to -20.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Allowed elevation offset in range from 0° to 45°, default: 0°
        * Current elevation offset value is set to 0°
  * Preset with id 3:
    * Has no associated PresetKind
    * Has English label "Live"
    * Contains four audio elements:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Bed"
        * No user interactivity is allowed
      * Audio element with id 30:
        * Has no associated ContentKind
        * Has English label "PA"
        * Audio content is in English language
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: -20.0 dB
        * Current prominence level value is set to -20.0 dB
        * Muting is not allowed
</details>

MPEG-H Browser UI basic theme example:

<img src="img_ui_xml_ui_example2.png" width="50%">

## Example 3

<details>
<summary>Example 3 AudioSceneConfig XML</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<AudioSceneConfig uuid="00500000-0000-0000-0000-000000000000" version="11.0" configChanged="false">
  <DRCInfo>
    <drcSetEffectAvailable index="0" />
    <drcSetEffectAvailable index="1" />
    <drcSetEffectAvailable index="2" />
    <drcSetEffectAvailable index="3" />
    <drcSetEffectAvailable index="4" />
    <drcSetEffectAvailable index="5" />
    <drcSetEffectAvailable index="6" />
  </DRCInfo>
  <presets>
    <preset id="28" isActive="true" isDefault="true" isAvailable="true">
      <customKind>
        <description langCode="eng">Default</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind langCode="eng">
          <description langCode="eng">Stadium Background Mix</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElementSwitch id="10" isAvailable="true" isActionAllowed="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <audioElements>
          <audioElement id="100" isActive="true" isDefault="true" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="10" />
            <customKind langCode="eng">
              <description langCode="eng">Neutral Commentator</description>
            </customKind>
          </audioElement>
          <audioElement id="101" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="10" />
            <customKind langCode="eng">
              <description langCode="eng">Home Commentator</description>
            </customKind>
          </audioElement>
          <audioElement id="102" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="10" />
            <customKind langCode="eng">
              <description langCode="eng">Away Commentator</description>
            </customKind>
          </audioElement>
        </audioElements>
        <customKind>
          <description langCode="eng">Commentator</description>
          <description langCode="ger">Kommentator</description>
        </customKind>
      </audioElementSwitch>
    </preset>
    <preset id="29" isActive="false" isDefault="false" isAvailable="true">
      <kind table="PresetTable" code="5" />
      <customKind>
        <description langCode="eng">Dialog Boost</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind langCode="eng">
          <description langCode="eng">Stadium Background Mix</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElementSwitch id="10" isAvailable="true" isActionAllowed="true">
        <prominenceLevelProp min="-20.0" max="12.0" def="6.0" val="6.0" isActionAllowed="true" />
        <audioElements>
          <audioElement id="100" isActive="true" isDefault="true" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="10" />
            <customKind langCode="eng">
              <description langCode="eng">Neutral Commentator</description>
            </customKind>
          </audioElement>
          <audioElement id="101" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="10" />
            <customKind langCode="eng">
              <description langCode="eng">Home Commentator</description>
            </customKind>
          </audioElement>
          <audioElement id="102" isActive="false" isDefault="false" isAvailable="true"
            isSelectable="true">
            <kind table="ContentKindTable" code="10" />
            <customKind langCode="eng">
              <description langCode="eng">Away Commentator</description>
            </customKind>
          </audioElement>
        </audioElements>
        <customKind>
          <description langCode="eng">Commentator</description>
          <description langCode="ger">Kommentator</description>
        </customKind>
      </audioElementSwitch>
    </preset>
    <preset id="30" isActive="false" isDefault="false" isAvailable="true">
      <customKind>
        <description langCode="eng">Stadium</description>
      </customKind>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind langCode="eng">
          <description langCode="eng">Stadium Background Mix</description>
        </customKind>
      </nonInteractiveAudioElement>
      <audioElement id="115" isAvailable="true">
        <prominenceLevelProp min="-30.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="45.0" val="45.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="10" />
        <customKind langCode="eng">
          <description langCode="eng">Stadium PA</description>
        </customKind>
      </audioElement>
    </preset>
  </presets>
</AudioSceneConfig>
```
</details>

<details>
<summary>Example 3 description</summary>

* All DRC effects are available
* Three available presets:
  * Preset with id 28:
    * Has no associated PresetKind
    * Has English label "Default"
    * Is currently active preset
    * Is defined as default preset
    * Contains one audio element and one audio element switch group:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Stadium Background Mix"
        * Audio content is in English language
        * No user interactivity is allowed
      * Audio element switch group with id 10:
        * Group label in English is "Commentator"
        * Group label in German is "Kommentator"
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Positioning is not allowed
        * Available options:
          * Audio element with id 100:
            * Audio content is of ContentKind 10 (= "commentary")
            * is currently active option
            * is default option
            * can be selected
            * Has English label "Neutral Commentator"
            * Audio content is in English language
          * Audio element with id 101:
            * Audio content is of ContentKind 10 (= "commentary")
            * can be selected
            * Has English label "Home Commentator"
            * Audio content is in English language
          * Audio element with id 102:
            * Audio content is of ContentKind 10 (= "commentary")
            * can be selected
            * Has English label "Away Commentator"
            * Audio content is in English language
  * Preset with id 29:
    * Is of PresetKind 5 (= "hearing impaired (light)")
    * Has English label "Dialog Boost"
    * Contains one audio element and one audio element switch group:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Stadium Background Mix"
        * Audio content is in English language
        * No user interactivity is allowed
      * Audio element switch group with id 10:
        * Group label in English is "Commentator"
        * Group label in German is "Kommentator"
        * Allowed prominence level in range from -20.0 dB to 12.0 dB, default: 6.0 dB
        * Current prominence level value is set to 6.0 dB
        * Muting is not allowed
        * Positioning is not allowed
        * Available options:
          * Audio element with id 100:
            * Audio content is of ContentKind 10 (= "commentary")
            * is currently active option
            * is default option
            * can be selected
            * Has English label "Neutral Commentator"
            * Audio content is in English language
          * Audio element with id 101:
            * Audio content is of ContentKind 10 (= "commentary")
            * can be selected
            * Has English label "Home Commentator"
            * Audio content is in English language
          * Audio element with id 102:
            * Audio content is of ContentKind 10 (= "commentary")
            * can be selected
            * Has English label "Away Commentator"
            * Audio content is in English language
  * Preset with id 30:
    * Has no associated PresetKind
    * Has English label "Stadium"
    * Contains two audio elements:
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Stadium Background Mix"
        * Audio content is in English language
        * No user interactivity is allowed
      * Audio element with id 115:
        * Audio content is of ContentKind 10 (= "commentary")
        * Has English label "Stadium PA"
        * Audio content is in English language
        * Allowed prominence level in range from -30.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 45°
        * Current azimuth offset value is set to 45°
        * Elevation offset is not allowed
</details>

MPEG-H Browser UI basic theme example:

<img src="img_ui_xml_ui_example3.png" width="50%">

## Example 4

<details>
<summary>Example 4 AudioSceneConfig XML</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<AudioSceneConfig uuid="00600000-0000-0000-0000-000000000000" version="11.0" configChanged="false">
  <DRCInfo>
    <drcSetEffectAvailable index="0" />
    <drcSetEffectAvailable index="1" />
    <drcSetEffectAvailable index="2" />
    <drcSetEffectAvailable index="3" />
    <drcSetEffectAvailable index="4" />
    <drcSetEffectAvailable index="5" />
    <drcSetEffectAvailable index="6" />
  </DRCInfo>
  <presets>
    <preset id="50" isActive="true" isDefault="true" isAvailable="true">
      <customKind>
        <description langCode="eng">Default</description>
      </customKind>
      <audioElement id="20" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="false" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <elevationProp min="0.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Lead Vocals</description>
        </customKind>
      </audioElement>
      <audioElement id="21" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="false" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Guitar</description>
        </customKind>
      </audioElement>
      <audioElement id="22" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="false" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Piano</description>
        </customKind>
      </audioElement>
      <audioElement id="23" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="false" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Drums</description>
        </customKind>
      </audioElement>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Background</description>
        </customKind>
      </nonInteractiveAudioElement>
    </preset>
    <preset id="51" isActive="false" isDefault="false" isAvailable="true">
      <customKind>
        <description langCode="eng">Karaoke</description>
      </customKind>
      <audioElement id="21" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="false" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Guitar</description>
        </customKind>
      </audioElement>
      <audioElement id="22" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="false" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Piano</description>
        </customKind>
      </audioElement>
      <audioElement id="23" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="false" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Drums</description>
        </customKind>
      </audioElement>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Background</description>
        </customKind>
      </nonInteractiveAudioElement>
    </preset>
    <preset id="52" isActive="false" isDefault="false" isAvailable="true">
      <customKind>
        <description langCode="eng">Custom Mix</description>
      </customKind>
      <audioElement id="20" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="6.0" val="6.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <elevationProp min="0.0" max="90.0" def="20.0" val="20.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Lead Vocals</description>
        </customKind>
      </audioElement>
      <audioElement id="21" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Guitar</description>
        </customKind>
      </audioElement>
      <audioElement id="22" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Piano</description>
        </customKind>
      </audioElement>
      <audioElement id="23" isAvailable="true">
        <prominenceLevelProp min="-12.0" max="12.0" def="0.0" val="0.0" isActionAllowed="true" />
        <azimuthProp min="-90.0" max="90.0" def="0.0" val="0.0" isActionAllowed="true" />
        <kind table="ContentKindTable" code="3" />
        <customKind>
          <description langCode="eng">Drums</description>
        </customKind>
      </audioElement>
      <nonInteractiveAudioElement id="0" isAvailable="true">
        <customKind>
          <description langCode="eng">Background</description>
        </customKind>
      </nonInteractiveAudioElement>
    </preset>
  </presets>
</AudioSceneConfig>
```
</details>
<details>
<summary>Example 4 description</summary>

* All DRC effects are available
* Three available presets:
  * Preset with id 50:
    * Has no associated PresetKind
    * Is currently active preset
    * Is defined as default preset
    * Has English label "Default"
    * Contains five audio elements:
      * Audio element with id 20:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Lead Vocals"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
        * Disabled elevation offset interactivity
      * Audio element with id 21:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Guitar"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
      * Audio element with id 22:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Piano"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
      * Audio element with id 23:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Drums"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Background"
        * No user interactivity is allowed
  * Preset with id 51:
    * Has no associated PresetKind
    * Has English label "Karaoke"
    * Contains four audio elements:
      * Audio element with id 21:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Guitar"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
      * Audio element with id 22:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Piano"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
      * Audio element with id 23:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Drums"
        * Disabled prominence interactivity
        * Muting is not allowed
        * Disabled azimuth offset interactivity
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Background"
        * No user interactivity is allowed
  * Preset with id 52:
    * Has no associated PresetKind
    * Has English label "Custom Mix"
    * Contains five audio elements:
      * Audio element with id 20:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Lead Vocals"
        * Allowed prominence level in range from -12.0 dB to 12.0 dB, default: 6.0 dB
        * Current prominence level value is set to 6.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Allowed elevation offset in range from 0° to 90°, default: 20°
        * Current elevation offset value is set to 20°
      * Audio element with id 21:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Guitar"
        * Allowed prominence level in range from -12.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Elevation offset is not allowed
      * Audio element with id 22:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Piano"
        * Allowed prominence level in range from -12.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Elevation offset is not allowed
      * Audio element with id 23:
        * Audio content is of ContentKind 3 (= "music")
        * Has English label "Drums"
        * Allowed prominence level in range from -12.0 dB to 12.0 dB, default: 0.0 dB
        * Current prominence level value is set to 0.0 dB
        * Muting is not allowed
        * Allowed azimuth offset in range from -90° to 90°, default: 0°
        * Current azimuth offset value is set to 0°
        * Elevation offset is not allowed
      * Audio element with id 0:
        * Has no associated ContentKind
        * Has English label "Background"
        * No user interactivity is allowed

</details>

MPEG-H Browser UI basic theme example:

<img src="img_ui_xml_ui_example4.png" width="50%">

# Full UI manager XML schema

<details>

<summary>IIS MPEG-UI manager XML interface V11.0</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- IIS MPEG-UI manager XML interface V11.0 -->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" attributeFormDefault="unqualified">
  <xs:element name="AudioSceneConfig">
    <xs:annotation>
      <xs:documentation>audio scene content description</xs:documentation>
    </xs:annotation>
    <xs:complexType>
      <xs:sequence minOccurs="0" maxOccurs="1">
        <xs:element name="DRCInfo" type="DRCInfo"/>
        <xs:element name="presets">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="preset" type="Preset" minOccurs="0" maxOccurs="unbounded"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute name="uuid" type="guid" use="required"/>
      <xs:attribute name="version" use="required" fixed="11.0"/>
      <xs:attribute name="configChanged" type="xs:boolean" use="required"/>
    </xs:complexType>
  </xs:element>
  <xs:complexType name="DRCInfo">
    <xs:sequence minOccurs="0" maxOccurs="16">
      <xs:element name="drcSetEffectAvailable">
        <xs:complexType>
          <xs:attribute name="index" type="xs:unsignedInt" use="required"/>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="Preset">
    <xs:sequence>
      <xs:element name="kind" type="PresetTable" minOccurs="0"/>
      <xs:element name="customKind" type="CustomDescriptor" minOccurs="0"/>
      <xs:choice minOccurs="0" maxOccurs="unbounded">
        <xs:element name="audioElement" type="AudioElement"/>
        <xs:element name="audioElementSwitch" type="AudioElementSwitch"/>
        <xs:element name="nonInteractiveAudioElement" type="NonInteractiveAudioElement"/>
        <xs:element name="nonInteractiveAudioElementSwitch" type="NonInteractiveAudioElementSwitch"/>
      </xs:choice>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int" use="required"/>
    <xs:attribute name="isActive" type="xs:boolean" use="required"/>
    <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
    <xs:attribute name="isDefault" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="AudioElement">
    <xs:sequence>
      <xs:element name="prominenceLevelProp" type="ProminenceLevelProperty" minOccurs="0"/>
      <xs:element name="mutingProp" type="MutingProperty" minOccurs="0"/>
      <xs:element name="azimuthProp" type="AzimuthProperty" minOccurs="0"/>
      <xs:element name="elevationProp" type="ElevationProperty" minOccurs="0"/>
      <xs:element name="kind" type="AudioElementKind" minOccurs="0"/>
      <xs:element name="customKind" type="CustomAudioElementKind" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int" use="required"/>
    <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="NonInteractiveAudioElement">
    <xs:sequence>
      <xs:element name="kind" type="AudioElementKind" minOccurs="0"/>
      <xs:element name="customKind" type="CustomAudioElementKind" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int" use="required"/>
    <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="AudioElementSwitch">
    <xs:sequence>
      <xs:element name="prominenceLevelProp" type="ProminenceLevelProperty" minOccurs="0"/>
      <xs:element name="mutingProp" type="MutingProperty" minOccurs="0"/>
      <xs:element name="azimuthProp" type="AzimuthProperty" minOccurs="0"/>
      <xs:element name="elevationProp" type="ElevationProperty" minOccurs="0"/>
      <xs:element name="audioElements">
        <xs:complexType>
          <xs:sequence>
            <xs:element name="audioElement" type="AudioElementSwitchItem" maxOccurs="unbounded"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
      <xs:element name="kind" type="SwitchKindTable" minOccurs="0"/>
      <xs:element name="customKind" type="CustomDescriptor" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int" use="required"/>
    <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
    <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="NonInteractiveAudioElementSwitch">
    <xs:sequence>
      <xs:element name="audioElement" type="NonInteractiveAudioElement"/>
      <xs:element name="kind" type="SwitchKindTable" minOccurs="0"/>
      <xs:element name="customKind" type="CustomDescriptor" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int" use="required"/>
    <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="AudioElementSwitchItem">
    <xs:sequence>
      <xs:element name="kind" type="AudioElementKind" minOccurs="0"/>
      <xs:element name="customKind" type="CustomAudioElementKind" minOccurs="0"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:int" use="required"/>
    <xs:attribute name="isActive" type="xs:boolean" use="required"/>
    <xs:attribute name="isAvailable" type="xs:boolean" use="required"/>
    <xs:attribute name="isSelectable" type="xs:boolean" default="true"/>
    <xs:attribute name="isDefault" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="CustomAudioElementKind">
    <xs:complexContent>
      <xs:extension base="CustomDescriptor">
        <xs:attribute name="langCode" type="ISO639-2_3-letter-code"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="AudioElementKind">
    <xs:complexContent>
      <xs:extension base="ContentKindTable">
        <xs:attribute name="langCode" type="ISO639-2_3-letter-code"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="CustomDescriptor">
    <xs:sequence>
      <xs:element name="description" type="LocalizedString" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
  <xs:simpleType name="ISO639-2_3-letter-code">
    <xs:restriction base="xs:string">
      <xs:pattern value="[a-z]{3}"/>
    </xs:restriction>
  </xs:simpleType>
  <xs:complexType name="LocalizedString">
    <xs:simpleContent>
      <xs:extension base="xs:string">
        <xs:attribute name="langCode" type="ISO639-2_3-letter-code" use="required"/>
        <xs:attribute name="isPreferred" type="xs:boolean"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
  <xs:complexType name="PropertyCommon">
    <xs:attribute name="isActionAllowed" type="xs:boolean" use="required"/>
  </xs:complexType>
  <xs:complexType name="ProminenceLevelProperty">
    <xs:complexContent>
      <xs:extension base="PropertyCommon">
        <xs:attribute name="min" type="xs:decimal" use="required"/>
        <xs:attribute name="max" type="xs:decimal" use="required"/>
        <xs:attribute name="val" type="xs:decimal" use="required"/>
        <xs:attribute name="def" type="xs:decimal" use="required"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="MutingProperty">
    <xs:complexContent>
      <xs:extension base="PropertyCommon">
        <xs:attribute name="val" type="xs:boolean" use="required"/>
        <xs:attribute name="def" type="xs:boolean" use="required"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="ElevationProperty">
    <xs:complexContent>
      <xs:extension base="PropertyCommon">
        <xs:attribute name="min" type="xs:decimal" use="required"/>
        <xs:attribute name="max" type="xs:decimal" use="required"/>
        <xs:attribute name="val" type="xs:decimal" use="required"/>
        <xs:attribute name="def" type="xs:decimal" use="required"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="AzimuthProperty">
    <xs:complexContent>
      <xs:extension base="PropertyCommon">
        <xs:attribute name="min" type="xs:decimal" use="required"/>
        <xs:attribute name="max" type="xs:decimal" use="required"/>
        <xs:attribute name="val" type="xs:decimal" use="required"/>
        <xs:attribute name="def" type="xs:decimal" use="required"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="AbstractTable">
    <xs:attribute name="code" use="required">
      <xs:simpleType>
        <xs:restriction base="xs:unsignedByte">
          <xs:minInclusive value="0"/>
          <xs:maxInclusive value="255"/>
        </xs:restriction>
      </xs:simpleType>
    </xs:attribute>
    <xs:attribute name="alias" type="xs:string"/>
  </xs:complexType>
  <xs:complexType name="PresetTable">
    <xs:complexContent>
      <xs:extension base="AbstractTable">
        <xs:attribute name="table" type="xs:string" use="required" fixed="PresetTable"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="ContentKindTable">
    <xs:complexContent>
      <xs:extension base="AbstractTable">
        <xs:attribute name="table" type="xs:string" use="required" fixed="ContentKindTable"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:complexType name="SwitchKindTable">
    <xs:complexContent>
      <xs:extension base="AbstractTable">
        <xs:attribute name="table" type="xs:string" use="required" fixed="SwitchKindTable"/>
      </xs:extension>
    </xs:complexContent>
  </xs:complexType>
  <xs:element name="ActionEvent">
    <xs:complexType>
      <xs:attribute name="uuid" type="guid" use="required"/>
      <xs:attribute name="version" use="required" fixed="11.0"/>
      <xs:attribute name="actionType" type="xs:int" use="required"/>
      <xs:attribute name="paramInt" type="xs:int"/>
      <xs:attribute name="paramFloat" type="xs:decimal"/>
      <xs:attribute name="paramText" type="xs:string"/>
      <xs:attribute name="paramBool" type="xs:boolean"/>
    </xs:complexType>
  </xs:element>
  <xs:simpleType name="guid">
    <xs:restriction base="xs:string">
      <xs:pattern value="([0-9a-fA-F]){8}-([0-9a-fA-F]){4}-([0-9a-fA-F]){4}-([0-9a-fA-F]){4}-([0-9a-fA-F]){12}"/>
    </xs:restriction>
  </xs:simpleType>
</xs:schema>

```

</details>

# References

<b id="f1">1</b>: [ISO/IEC 23008-3:2022][isoiec23008-3]

[GUID]: https://en.wikipedia.org/wiki/Globally_unique_identifier
[iso639-2]: https://www.loc.gov/standards/iso639-2/php/code_list.php
[isoiec23008-3]: https://www.iso.org/standard/83525.html
[MPEG-H UI manager]: MPEG-H-UI-manager
