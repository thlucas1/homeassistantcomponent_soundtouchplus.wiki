# Introduction

The SoundTouchPlus integration supports the following custom services.

# Service Availability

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
<capabilities deviceID="9070658C9D4A">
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
<capabilities deviceID="E8EB11B9B723">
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

`http://192.168.1.1/supportedURLs`
```
<?xml version="1.0" encoding="UTF-8" ?>
<supportedURLs deviceID="9070658C9D4A">
    <URL location="/info" />
    <URL location="/capabilities" />
    <URL location="/powerManagement" />
    <URL location="/pushCustomerSupportInfoToMarge" />
    <URL location="/netStats" />
    <URL location="/setMargeAccount" />
    <URL location="/name" />
    <URL location="/storePreset" />
    <URL location="/networkInfo" />
    <URL location="/removePreset" />
    <URL location="/presets" />
    <URL location="/clockDisplay" />
    <URL location="/clockTime" />
    <URL location="/setMusicServiceAccount" />
    <URL location="/setMusicServiceOAuthAccount" />
    <URL location="/sources" />
    <URL location="/key" />
    <URL location="/nameSource" />
    <URL location="/searchStation" />
    <URL location="/addStation" />
    <URL location="/removeStation" />
    <URL location="/genreStations" />
    <URL location="/select" />
    <URL location="/bookmark" />
    <URL location="/nowPlaying" />
    <URL location="/now_playing" />
    <URL location="/nowSelection" />
    <URL location="/pdo" />
    <URL location="/removeMusicServiceAccount" />
    <URL location="/introspect" />
    <URL location="/volume" />
    <URL location="/DSPMonoStereo" />
    <URL location="/bass" />
    <URL location="/bassCapabilities" />
    <URL location="/setZone" />
    <URL location="/getZone" />
    <URL location="/addZoneSlave" />
    <URL location="/removeZoneSlave" />
    <URL location="/addGroup" />
    <URL location="/removeGroup" />
    <URL location="/getGroup" />
    <URL location="/updateGroup" />
    <URL location="/supportedURLs" />
    <URL location="/pairLightswitch" />
    <URL location="/cancelPairLightswitch" />
    <URL location="/factoryDefault" />
    <URL location="/language" />
    <URL location="/search" />
    <URL location="/navigate" />
    <URL location="/playbackRequest" />
    <URL location="/sourceDiscoveryStatus" />
    <URL location="/notification" />
    <URL location="/swUpdateStart" />
    <URL location="/swUpdateAbort" />
    <URL location="/swUpdateQuery" />
    <URL location="/swUpdateCheck" />
    <URL location="/performWirelessSiteSurvey" />
    <URL location="/addWirelessProfile" />
    <URL location="/getActiveWirelessProfile" />
    <URL location="/stationInfo" />
    <URL location="/balance" />
    <URL location="/getBCOReset" />
    <URL location="/setBCOReset" />
    <URL location="/trackInfo" />
    <URL location="/setup" />
    <URL location="/slaveMsg" />
    <URL location="/masterMsg" />
    <URL location="/serviceAvailability" />
    <URL location="/test" />
    <URL location="/listMediaServers" />
    <URL location="/requestToken" />
    <URL location="/soundTouchConfigurationStatus" />
    <URL location="/clearPairedList" />
    <URL location="/enterPairingMode" />
    <URL location="/selectLastWiFiSource" />
    <URL location="/selectLastSoundTouchSource" />
    <URL location="/selectLastSource" />
    <URL location="/marge" />
    <URL location="/selectPreset" />
    <URL location="/enterBluetoothPairing" />
    <URL location="/clearBluetoothPaired" />
    <URL location="/standby" />
    <URL location="/lowPowerStandby" />
    <URL location="/systemtimeout" />
    <URL location="/powersaving" />
    <URL location="/userActivity" />
    <URL location="/recents" />
    <URL location="/speaker" />
    <URL location="/userRating" />
    <URL location="/userPlayControl" />
    <URL location="/selectLocalSource" />
    <URL location="/userTrackControl" />
    <URL location="/setProductSerialNumber" />
    <URL location="/setProductSoftwareVersion" />
    <URL location="/setPairedStatus" />
    <URL location="/setPairingStatus" />
    <URL location="/criticalError" />
    <URL location="/marge" />
    <URL location="/playNotification" />
    <URL location="/setWiFiRadio" />
    <URL location="/bluetoothInfo" />
    <URL location="/setComponentSoftwareVersion" />
    <URL location="/rebroadcastlatencymode" />
</supportedURLs>
```


# Service: Adjust Audio Tone Levels
This service adjusts the Bass and Treble values for SoundTouch devices that support the audiotonecontrols feature.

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