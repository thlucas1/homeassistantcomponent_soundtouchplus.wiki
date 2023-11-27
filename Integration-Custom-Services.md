The SoundTouchPlus integration supports the following custom services.

# HowTo Determine 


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