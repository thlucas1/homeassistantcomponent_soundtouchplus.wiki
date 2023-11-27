# Introduction

Each SoundTouch device hosts a webservices API, which responds to standard http GET and PUT requests on port 8090 of the IPv4 address assigned to the device.  In our examples below, the IPv4 address of the ST-10 device is `192.168.0.10` and the ST-300 device is 192.168.0.30; change the IPv4 address of any example commands to your environment specifics when issuing these commands in your environment.

SoundTouch devices can support different features between devices; which features a device supports can be determined by querying the `/capabilities` and `/supportedURLs` webservice API's.  The output of these service calls will determine if the device that was queried supports a given feature or not.

The following shows the webservices API command output generated from two different SoundTouch devices, an ST-10 Wireless Bookshelf Speaker, and an ST-300 SoundBar with Wireless Subwoofer.  Notice the differences in the `<capability name=...` items, as well as the `<networkConfig>` child nodes.

Command: 
```
http://192.168.1.1/capabilities
```

Command Output (ST-10 Bookshelf Speaker):
```
<?xml version="1.0" encoding="UTF-8" ?>
<capabilities deviceID="123456789010">
    <networkConfig>
        <dualMode>true</dualMode>
        <wsapiproxy>true</wsapiproxy>
        <allInterfacesSupported />
        <wlanInterfaces />
        <security />
    </networkConfig>
    <dspCapabilities>
        <dspMonoStereo available="false" />
    </dspCapabilities>
    <lightswitch>false</lightswitch>
    <clockDisplay>false</clockDisplay>
    <capability name="systemtimeout" url="/systemtimeout" info="" />
    <capability name="rebroadcastlatencymode" url="/rebroadcastlatencymode" info="" />
    <lrStereoCapable>true</lrStereoCapable>
    <bcoresetCapable>false</bcoresetCapable>
    <disablePowerSaving>true</disablePowerSaving>
</capabilities>
```
Command Output (ST-300 SoundBar with Wireless Subwoofer):
```
<?xml version="1.0" encoding="UTF-8" ?>
<capabilities deviceID="123456789300">
    <networkConfig>
        <dualMode>true</dualMode>
        <wsapiproxy>true</wsapiproxy>
        <allInterfacesSupported />
        <wlanInterfaces />
        <security />
    </networkConfig>
    <dspCapabilities>
        <dspMonoStereo available="false" />
    </dspCapabilities>
    <lightswitch>false</lightswitch>
    <clockDisplay>false</clockDisplay>
    <capability name="audiodspcontrols" url="/audiodspcontrols" info="" />
    <capability name="audiospeakerattributeandsetting" url="/audiospeakerattributeandsetting" info="" />
    <capability name="productcechdmicontrol" url="/productcechdmicontrol" info="" />
    <capability name="producthdmiassignmentcontrols" url="/producthdmiassignmentcontrols" info="" />
    <capability name="audioproducttonecontrols" url="/audioproducttonecontrols" info="" />
    <capability name="audioproductlevelcontrols" url="/audioproductlevelcontrols" info="" />
    <capability name="systemtimeoutcontrol" url="/systemtimeoutcontrol" info="" />
    <capability name="rebroadcastlatencymode" url="/rebroadcastlatencymode" info="" />
    <lrStereoCapable>false</lrStereoCapable>
    <bcoresetCapable>false</bcoresetCapable>
    <disablePowerSaving>false</disablePowerSaving>
</capabilities>
```

# Service: Adjust Audio Tone Levels
This service adjusts the Bass and Treble values for SoundTouch devices that support the `audiotonecontrols` feature.

## Example YAML
```
service: soundtouchplus.audio_tone_levels
data:
  entity_id: media_player.soundtouch_livingroom
  bass_level: 50
  treble_level: 50
```

  fields:
    entity_id:
      name: Entity ID
      description: Entity ID of the SoundTouch device whose audio tone levels will be adjusted.
      example: "media_player.soundtouch_livingroom"
      required: true
      selector:
        entity:
          integration: soundtouchplus
          domain: media_player
    bass_level:
      name: Bass Level
      description: The bass level to set.
      example: 50
      required: true
      selector:
        number:
          min: -100
          max: 100
          step: 25
          mode: slider
    treble_level:
      name: Treble Level
      description: The treble level to set.
      example: 50
      required: true
      selector:
        number:
          min: -100
          max: 100
          step: 25
          mode: slider