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
Adjusts the Bass and Treble values for SoundTouch devices that support the `/audioproducttonecontrols` feature.  This allows both the bass and treble values to be adjusted.

#### Parameters
All parameters are required unless otherwise noted.
- entity_id - Entity ID of the SoundTouch device whose audio tone levels will be adjusted.
- bass_level - The bass level to set; range is -100 to +100.
- treble_level - The treble level to set; range is -100 to +100.

#### Example YAML
```
service: soundtouchplus.audio_tone_levels
data:
  entity_id: media_player.soundtouch_livingroom
  bass_level: 50
  treble_level: 50
```


# Service: Play Handoff
Handoff playing source from one SoundTouch device to another.

#### Parameters
All parameters are required unless otherwise noted.
- entity_id_from - Entity ID of the SoundTouch device that is currently playing.
- entity_id_to - Entity ID of the SoundTouch device that needs to play what the 'from' device is currently playing.
- restore_volume - True to handoff the FROM device volume level to the TO device; False (default) to leave the TO device volume level as-is.
- snapshot_only - True to only handoff the snapshot and not trigger the restore and power off; False (default) to handoff the snapshot, restore it, and power off the FROM device.

#### Example YAML
```
service: soundtouchplus.play_handoff
data:
  entity_id_from: media_player.soundtouch_livingroom
  entity_id_to: media_player.soundtouch_bedroom
  restore_volume: true
  snapshot_only: true
```
