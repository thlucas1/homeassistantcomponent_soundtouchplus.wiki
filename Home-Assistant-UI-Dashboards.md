The following dashboards are useful to me in my environment, so I thought I would post them here in case they are useful to you as well.

# Preset List
Displays the current SoundTouch preset list for a given device.  

The list is automatically syncronized (if websockets are enabled) if presets are updated by applications outside of Home Assistant (e.g. SoundTouch App, Press / Hold of a preset button on the device, via the Python 3 BoseSoundTouchApi, etc).  

#### Screenshot Examples:
![image](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/assets/38439576/263ae624-9f89-4773-87b0-4730109a2538)

#### Requirements
The following are required in order to use this dashboard:
- HACS entity_id - Entity ID of the SoundTouch device whose audio tone levels will be adjusted.

#### Example YAML
```
service: soundtouchplus.audio_tone_levels
data:
  entity_id: media_player.soundtouch_livingroom
  bass_level: 50
  treble_level: 50
```


