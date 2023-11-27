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


# Service: Play TTS Message
Play Text-To-Speech notification on a SoundTouch device.  Note that this is limited to ST-10,20,30 devices, as Bose ST-300 does not support notifications (AFAIK).

The default service to use is Google Translate, with an american translation language.

#### Parameters
All parameters are required unless otherwise noted.
- entity_id - Entity ID of the SoundTouch device to play the message.
- message - The message that will be converted from text to speech and played on the device.
- artist - (optional) The message text that will appear in the NowPlaying Artist node; if omitted, default is "TTS Notification".
- album - (optional) The message text that will appear in the NowPlaying Album node; if omitted, default is "Google TTS".
- track - (optional) The message text that will appear in the NowPlaying Track node; if omitted, default is the message value.
- tts_url - (optional) The Text-To-Speech url used to translate the message.  The value should contain a "{saytext}" format parameter, that will be used to insert the encoded message text.  
default: `http://translate.google.com/translate_tts?ie=UTF-8&tl=EN&client=tw-ob&q={saytext}``
- volume_level - (optional) The temporary volume level that will be used when the message is played.  Specify a value of zero to play at the current volume.  Default is zero, range is 0 to 100.
- app_key - (optional) Bose Developer API application key; if omitted, defaults to a pre-defined App Developer Key.

#### Example YAML - English Voice
```
service: soundtouchplus.play_tts
data:
  entity_id: media_player.soundtouch_livingroom
  message: Hello World
  volume_level: 50
  ```
#### Example YAML - Dutch Voice
```
service: soundtouchplus.play_tts
data:
  entity_id: media_player.soundtouch_livingroom
  message: Hello World
  artist: TTS Notification
  album: Google TTS
  track: Hello World
  tts_url: >-
    http://translate.google.com/translate_tts?ie=UTF-8&tl=DE&client=tw-ob&q={saytext}
  volume_level: 50
  ```
#### Example YAML - Custom Status Messages
```
service: soundtouchplus.play_tts
data:
  entity_id: media_player.soundtouch_livingroom
  message: There is someone at the front door.
  artist: Camera Alert
  album: Motion Detected
  track: Front Door
  volume_level: 75
  ```


# Service: Play URL Media
Play media content from a URL on a SoundTouch device.

#### Parameters
All parameters are required unless otherwise noted.
- entity_id - Entity ID of the SoundTouch device to play the media.
- url - The url to play; value must start with http or https.
- artist - (optional) The message text that will appear in the NowPlaying Artist node; if omitted, default is "Unknown Artist".
- album - (optional) The message text that will appear in the NowPlaying Album node; if omitted, default is "Unknown Album".
- track - (optional) The message text that will appear in the NowPlaying Track node; if omitted, default is "Unknown Track".
- volume_level - (optional) The temporary volume level that will be used when the media is played.  Specify a value of zero to play at the current volume.  Default is zero, range is 0 - 100.
- app_key - (optional) Bose Developer API application key; if omitted, defaults to a pre-defined App Developer Key.
- get_metadata_from_url_file - (optional) If True, the artist, album, and song title metadata details will be retrieved from the ID3 header of the url content (if available); otherwise, False to use the artist, album, and song title arguments specified.

#### Example YAML - Play HTTPS URL
```
service: soundtouchplus.play_url
data:
  entity_id: media_player.soundtouch_livingroom
  url: >-
    https://freetestdata.com/wp-content/uploads/2021/09/Free_Test_Data_1MB_MP3.mp3
  artist: FreeTestData.com
  album: MP3 Test Data
  track: Free_Test_Data_1MB_MP3
  volume_level: 0
  ```
#### Example YAML - Play HTTP URL
```
service: soundtouchplus.play_url
data:
  entity_id: media_player.soundtouch_livingroom
  url: >-
    http://www.hyperion-records.co.uk/audiotest/14%20Clementi%20Piano%20Sonata%20in%20D%20major,%20Op%2025%20No%206%20-%20Movement%202%20Un%20poco%20andante.MP3
  artist: Clementi
  album: Movements Album
  track: Piano Sonata in D major
  volume_level: 0
  ```
#### Example YAML - Play HTTP URL with embedded MetaData
```
service: soundtouchplus.play_url
data:
  entity_id: media_player.soundtouch_livingroom
  url: >-
    http://homeassistant.local:8123/media/local/06%20Flawless.mp3?authSig=xxxx
  volume_level: 0
  get_metadata_from_url_file: true
  ```
